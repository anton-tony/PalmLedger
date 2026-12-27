# Palm Ledger

Palm Ledger is a desktop app for oil palm smallholders and estate owners in Malaysia. It records harvests and costs for each estate, and works out the business figures for Form B.

It is for a person who files as an individual. Your records stay on your computer unless you turn on iCloud sync. There is no account to create.

## What it does

- **Harvest.** Record the month's total from the mill, with its charges and your delivery slips. Slips can wait for their price.
- **Several estates.** Keep records for each estate, or divide one mill total over several estates by weight.
- **Costs and assets.** Record costs by category and supplier. The app works out capital and agriculture allowances.
- **Files.** Attach photos and PDF files, also from a phone on the same Wi-Fi.
- **Tax.** See the figures with their Form B and HK-1 item numbers. Save them as PDF or Excel, then lock the year after you file.
- **Windfall levy.** The app works out the levy from the palm oil prices that you enter.
- **Reports.** Ten reports cover years, estates, mills, charges, costs and suppliers.
- **Backups and sync.** Save all records in one backup file. Two Macs can share records through iCloud Drive, one Mac at a time.

## Download

Get the newest version from the [releases page](https://github.com/anton-tony/PalmLedger/releases/latest).

| Computer | File to download |
|---|---|
| Mac with an M1 or newer | Ends in `Mac.Apple.silicon.zip` |
| Mac with an Intel processor | Ends in `Mac.Intel.zip` |
| Windows, 64-bit | Ends in `Windows.zip` |

A Mac needs macOS 12 or newer. The Windows version has not been tested on a Windows computer.

The app has no Apple or Microsoft certificate, so your computer may warn you the first time:

- **macOS 15 or newer:** open the app and close the warning. Then open System Settings, choose Privacy & Security, and click Open Anyway.
- **macOS 12 to 14:** right-click the app and choose Open.
- **Windows:** unzip the whole folder and open `PalmLedger.exe`. If a warning shows, click More info, then Run anyway.

## Limits

Palm Ledger helps you prepare your figures. It is not tax advice. It does not work out personal reliefs, the tax payable, other income or the balance sheet items of Form B. Compare the figures with your form, and ask a tax agent when you are not sure.

## Build from the source code

You need the .NET 10 SDK.

```bash
dotnet test tests/PalmLedger.Tests
dotnet run --project src/PalmLedger.App -- practice.db
```

Without a file name, the app opens your real records. To build the Mac and Windows packages, run `./packaging/package.sh` on a Mac.

Never commit records, backups or receipts.
