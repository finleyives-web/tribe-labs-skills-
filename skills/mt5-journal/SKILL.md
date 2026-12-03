# MT5 Journal Import

Log MT5 trades into the Tribe Labs Journal without a live MT5 login.

- Use the investor password in MT5 itself for view-only access. Never share a master password.
- Export: MT5 History -> Save as Report -> CSV, one row per closed position.
- The Journal needs: broker UTC offset, exact symbol name, and starting balance.
- Import dedupes by broker ticket. Non-gold rows are skipped with a reason.
- Zone, whale confirmation, lesson, and exited-too-early still need manual tagging.
