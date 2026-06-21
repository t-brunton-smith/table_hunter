# OpenTable Reservation Hunter 🎯

Monitors OpenTable and **auto-books the instant a slot opens** for your target
restaurant, date, party size, and time window.

---

## Quick start

```bash
# 1. Install the single dependency
pip install -r requirements.txt

# 2. Run the hunter
python opentable_hunter.py \
  --restaurant-id  65880 \
  --restaurant-name "Carbone" \
  --date 2026-06-14 \
  --party-size 2 \
  --first-name Jane \
  --last-name  Smith \
  --email      jane@example.com \
  --ot-password "myOpenTablePass" \
  --earliest 18:00 \
  --latest   21:00 \
  --interval 30
```

The agent prints a live log and writes `hunter_state.json` with the latest
status after every check.

---

## How to find a restaurant's OpenTable ID

1. Open the restaurant's OpenTable page in your browser,
   e.g. `https://www.opentable.com/r/carbone-new-york`
2. Open DevTools → Network tab → filter by `availability`
3. Look for a numeric `restaurantId` in the query string or JSON body

Or grab it from the page source directly:

```bash
curl -s "https://www.opentable.com/r/carbone-new-york" \
  | grep -o '"restaurantId":[0-9]*'
```

---

## All options

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--restaurant-id` | ✅ | – | OpenTable numeric ID |
| `--restaurant-name` | ✅ | – | Name shown in logs |
| `--date` | ✅ | – | `YYYY-MM-DD` |
| `--party-size` | ✅ | – | Number of guests |
| `--first-name` | ✅ | – | Guest first name |
| `--last-name` | ✅ | – | Guest last name |
| `--email` | ✅ | – | OpenTable account email |
| `--ot-password` | – | `""` | OpenTable password (needed to confirm bookings) |
| `--phone` | – | `""` | Phone number |
| `--earliest` | – | `17:00` | Earliest acceptable slot (24 h) |
| `--latest` | – | `22:00` | Latest acceptable slot (24 h) |
| `--interval` | – | `30` | Seconds between checks |
| `--max-attempts` | – | `0` (∞) | Stop after N failed attempts |
| `--smtp-host` | – | `""` | SMTP server for e-mail alerts |
| `--smtp-port` | – | `587` | SMTP port |
| `--smtp-user` | – | `""` | SMTP login |
| `--smtp-pass` | – | `""` | SMTP password |
| `--alert-to` | – | same as `--email` | Address to receive confirmation |

---

## E-mail confirmation alerts (optional)

Supply `--smtp-*` flags and the agent will email you the moment a booking is
confirmed. Gmail example:

```bash
--smtp-host smtp.gmail.com \
--smtp-port 587 \
--smtp-user you@gmail.com \
--smtp-pass "your-app-password" \
--alert-to  you@gmail.com
```

Use a Gmail **App Password**, not your account password:
`Google Account → Security → 2-Step Verification → App passwords`

---

## Running in the background

### macOS / Linux

```bash
# Start in background, log to file
nohup python opentable_hunter.py [flags] > hunt.log 2>&1 &
echo "PID saved: $!"

# Watch the live log
tail -f hunt.log

# Stop the agent
kill <PID>
```

### Windows (PowerShell)

```powershell
Start-Process python -ArgumentList "opentable_hunter.py [flags]" `
  -RedirectStandardOutput hunt.log -WindowStyle Hidden
```

---

## State file

After every check the agent writes `hunter_state.json`:

```json
{
  "restaurant": "Carbone",
  "date": "2026-06-14",
  "party_size": 2,
  "attempts": 12,
  "confirmed": null,
  "last_updated": "2026-05-12T19:34:01"
}
```

Once booked, `"confirmed"` contains the full OpenTable confirmation object.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `401 Unauthorized` on booking | Double-check `--email` and `--ot-password` |
| No slots ever found | Verify `--restaurant-id` with the DevTools method above |
| Slot found but booking fails instantly | The slot was taken by another user in the same instant; the hunter will retry on the next cycle |
| API shape changed | Capture a fresh availability request in DevTools and update the GraphQL query in `opentable_hunter.py` |

---

## Notes & fair-use reminder

- OpenTable does not publish a public API. This tool uses the same JSON
  endpoints the website uses internally. Endpoint shapes may change without
  notice.
- Add a reasonable `--interval` (≥ 30 s) to avoid hammering their servers.
- This tool is for personal use only. Automated bulk-booking or reselling
  reservations violates OpenTable's Terms of Service.
