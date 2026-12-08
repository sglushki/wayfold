# Wayfold

Wayfold is a personal, open-source project for running a moving office. It follows a household move from the first phone call through estimating, dispatch, storage, delivery, and payment reconciliation. The office can run it on its own computer and export its records. Inspired by Granot OMS. A single installation represents one office. Everyone with an account can read all of that office’s records.

## Try it on Windows

Install Python 3.12 or 3.13 with the Python launcher. Extract the entire ZIP to a writable folder. Double-click **Start-Demo.bat** or open a terminal inside the extracted folder and run

```powershell
py -3 run.py --demo
```

The first launch downloads the pinned Python packages into a local virtual environment. Create your own administrator username and password in the terminal. Email is optional. Nothing appears as you type the password.

Your browser should open [the dispatch board](http://127.0.0.1:8000/). Keep the terminal open. Press Ctrl+C to stop. Run the same command again to resume.

## Try it on Debian

Install Python and virtual environment support if needed, then run the launcher from the project folder.

```sh
sudo apt install python3 python3-venv
python3 run.py --demo
```

On a headless machine, add `--no-browser`. The [operations guide](docs/OPERATIONS.md) covers connecting over SSH, backups, password recovery, and the optional Compose configuration.

## Five minutes in the demo

The fictional office starts with ten moves dated relative to your first launch. If you return another day, use the calendar to revisit the original week.

1. **Resolve a dispatch gap.** On the dispatch board, open the unassigned pickup for Casey Rivera. Try assigning Truck 12 to the existing afternoon window. The office flags an overlapping delivery. Try Truck 18 with Noah Bell and Ivy Lane instead. Reserve them past the arrival window if the work will take longer.
2. **Prepare the customer notice.** Open the envelope on the stop. Review the local time, copy the text, and try logging contact. Moving the appointment clears the old contact flag.
3. **Book a quote.** Open Morgan Lake under Moves, then Estimates. View revision 1. Record fictional acceptance and see the charge appear under Ledger. Post a sample payment to change the balance.
4. **Handle storage.** Open Storage and post the due cycle for North warehouse, B12. Check that move’s statement and the next billing date.
5. **Plan delivery.** Open Delivery queue. Draft a date-range notice for a move awaiting an appointment. Schedule a delivery and see it leave the queue.

Open Settings to edit office details and the separate pickup and delivery instructions. The demo never sends a message or collects money.

## Start empty

Omit `--demo` to create or reopen a separate office with its own sign-in, database, and secret. Each office persists between launches. Use `--port 8001` if another program uses port 8000.

| Area | Included in 0.1 |
| --- | --- |
| Customers and leads | Contact history, broker references, search, stage filters, manual follow-ups, CSV preview and import |
| Inventory and pricing | Room lists, quantity, volume, weight, handling notes, manual rates, discounts, dated estimate revisions |
| Booking | Record how the customer accepted the current revision, then post its charge once |
| Dispatch | Week navigation, daily stops, team and vehicle reservations, conflict checks across time zones, printable day sheets |
| Delivery | First available date, estimated date range, exact appointments, separate notice drafts, contact history |
| Billing | Charges, credits, payments, refunds, running balances, printable statements |
| Storage and claims | Slot occupancy, monthly cycles posted on request, claim handoffs and outcomes |
| Administration | Viewer, operator, and administrator accounts, office JSON export, move CSV export, SQLite backup |

## License

Wayfold is offered under the [GNU Affero General Public License, version 3 only](LICENSE) (SPDX `AGPL-3.0-only`), without warranty. The signed-in Source code link serves the locally built source archive. When modifying the software, update `SOURCES`, review the contents, rebuild the archive, and ensure remote users can obtain the corresponding source of the version they use. Dependencies retain their respective licenses.
