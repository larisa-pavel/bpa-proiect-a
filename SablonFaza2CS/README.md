# Proiect A: procesarea facturilor (faza 2, UiPath Studio, C#)

Robot clasic, construit pe `SablonFaza2CS`: proiect Process, Cross-platform, expresii C#. Lucrează doar prin API-ul hub-ului și urmează regulile din „Proiect A - Procesarea facturilor” și „01 Ghid student”. Conține și cererea de modificare CR-2 (furnizori preferați și sold mic pe comandă). Cât timp `features.preferred_suppliers` nu este `true` în `GET /config`, CR-2 nu schimbă nimic.

## Versiuni și pachete

- UiPath Studio 2026.0 sau mai nou (proiectul a pornit de la șablonul în Studio 26.10)
- `UiPath.System.Activities` 26.10.0, `UiPath.WebAPI.Activities` 2.5.2 (din șablon)
- `UiPath.PDF.Activities` (adăugat pentru Read PDF Text)
- Fără `UiPath.UIAutomation.Activities`. Fără Invoke Code și fără coded workflows: 0 linii.

## Cum se rulează

Din Studio:

```powershell
$env:BPA_HUB = "https://apb.majordom.tech"
$env:BPA_KEY = "..."   # cheia personală, niciodată în proiect
python bpa_runner.py --project A --suite public --manual
```

Puneți BASE_URL-ul afișat ca Default Value la argumentul `in_BaseUrl` din `Main.xaml`, rulați `Main.xaml`, apoi apăsați Enter. Ștergeți valoarea înainte de commit.

Din linia de comandă, cu uip CLI:

```bash
python bpa_runner.py --project A --suite public -- uip rpa run --file-path Main.xaml --project-dir "CALEA_PROIECTULUI" --input-arguments "in_BaseUrl={base_url}"
```

Testul de repornire: `--kill-after-writes 5 --invocations 2 --stop-command "uip rpa execution cancel --project-dir 'CALEA_PROIECTULUI'"` înainte de `--`.

## Structura

| Workflow | Ce face |
|---|---|
| `Main.xaml` | `GET /context`, `GET /config`, `GET /inbox`, `GET /history` (fără filtru). Parcurge inbox-ul în ordine, apoi trimite `POST /report` (cheia `report`; la 422 IDEMPOTENCY_KEY_REUSED: `report-2`, `report-3`, ...) |
| `ProcessDocument.xaml` | un document: istoricul (A-R18 și repornirea), descărcarea, extragerea, A-R15, regulile, `POST /decisions` (cheia `{document_id}:decision`), A-R17, notificările, intrarea din raport |
| `HubRequest.xaml` | din șablon, nemodificat: un apel, cu politica de reîncercare |

## Unde stă fiecare regulă

| Regulă | Workflow | Cod |
|---|---|---|
| A-R01 | `Rules/A_R01_ExtractXml.xaml`, `Rules/A_R01_ExtractPdf.xaml` (orice excepție la extragere = ilizibil, prinsă în `ProcessDocument`) | EXTRACTION_FAILED |
| A-R02 | `Rules/A_R02_SupplierUnknown.xaml` (404 la `GET /suppliers/{cui}`) | SUPPLIER_UNKNOWN |
| A-R03 | `Rules/A_R03_SupplierStatus.xaml` | SUPPLIER_INACTIVE, SUPPLIER_BLOCKED |
| A-R04 | `Rules/A_R04_PoMissing.xaml` | PO_MISSING |
| A-R05 | `Rules/A_R05_PoNotFound.xaml` (404 la `GET /purchase-orders/{po}`) | PO_NOT_FOUND |
| A-R06 | `Rules/A_R06_PoSupplierMismatch.xaml` | PO_SUPPLIER_MISMATCH |
| A-R07 | `Rules/A_R07_PoClosed.xaml` | PO_CLOSED |
| A-R08 | `Rules/A_R08_CurrencyMismatch.xaml` | CURRENCY_MISMATCH |
| A-R09 | `Rules/A_R09_Dates.xaml` | INVOICE_DATE_IN_FUTURE, DUE_DATE_BEFORE_ISSUE, INVOICE_BEFORE_PO |
| A-R10 | `Rules/A_R10_Arithmetic.xaml` | TOTAL_MISMATCH |
| A-R11 | `Rules/A_R11_VatRate.xaml` | VAT_RATE_INVALID |
| A-R12 | `Rules/A_R12_PoBalance.xaml` (soldul calculat în `ProcessDocument`) | PO_BALANCE_EXCEEDED |
| A-R13 | `Rules/A_R13_IbanMismatch.xaml` | IBAN_MISMATCH |
| A-R14 + A-R20 (CR-2) | `Rules/A_R14_R20_ApprovalLimit.xaml` | ABOVE_APPROVAL_LIMIT |
| A-R15 | `Rules/A_R15_Duplicate.xaml` | DUPLICATE_INVOICE |
| A-R16 | `Rules/A_R16_Notifications.xaml` | notificările din `notification_matrix` |
| A-R17 | `ProcessDocument.xaml`, „A-R17: 500 la toate cele 3 încercări?” | raport FAILED |
| A-R18 | `ProcessDocument.xaml`, „A-R18: decis de o rulare anterioară” | raport ALREADY_PROCESSED |
| A-R21 (CR-2) | `Rules/A_R21_LowPoRemaining.xaml` | LOW_PO_REMAINING |

Omiterile din enunț stau în condițiile regulilor. A-R03, A-R06 și A-R13 cer un furnizor găsit. A-R06, A-R07, A-R08, A-R12 și INVOICE_BEFORE_PO cer o comandă găsită. A-R12 se sare dacă A-R08 a dat cod. Rezultatul este REJECTED dacă un cod are clasa REJECTED, altfel MANUAL_REVIEW dacă există coduri, altfel APPROVED. Codurile se trimit sortate, fără repetări.

## Reporniri

- Fiecare document începe cu `GET /history?document_id=...`. Cu o decizie EARLIER_RUN, documentul este ALREADY_PROCESSED. Cu o decizie THIS_RUN, se trimit doar notificările care lipsesc din `GET /notifications?document_id=...`, iar documentul este RECORDED.
- A-R12: soldul este `remaining_balance` live, plus netul deciziilor APPROVED THIS_RUN ale documentelor de după el din inbox, cu același `po_number` (din `GET /history` citit la pornire).
- A-R15 ignoră deciziile THIS_RUN ale documentelor de după el din inbox. Deciziile EARLIER_RUN contează mereu.
- Cheile de idempotență sunt cele din enunț. Nu se folosesc ora sau valori aleatoare.
- La 503 RUN_PAUSED, `HubRequest` oprește robotul.

## Ipoteze

- PDF-ul e citit cu Read PDF Text. Rândurile `<etichetă>: <valoare>` se împart la două sau mai multe spații, iar dacă spațiile sunt comprimate, înaintea etichetelor Supplier și Customer. Rândul de mențiuni și rândurile tabelului (cu `|`) nu sunt citite ca etichete.
- Datele (`issue_date`, `order_date`, `valid_from`, `valid_to`, `business_date`) sunt `yyyy-MM-dd` și se compară ca text.
- `recipients` din `/config` este un obiect `{rol: adresă}`, iar `notification_matrix` este `{rezultat: [{recipient_role, template}]}`.
- CR-2: `preferred_auto_approval_limit` și `low_po_remaining` sunt chei de prim nivel în `/config`. Furnizorul are câmpul `preferred`.
