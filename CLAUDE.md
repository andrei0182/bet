# CLAUDE.md

Trei programe independente de fotbal. README.md are detaliile de folosire și toate variabilele; aici e doar ce trebuie știut înainte de a schimba codul.

| Program | Pachet | Ce face | Unde rulează |
|---|---|---|---|
| `main.py` | `betscraper/` | meciurile unei zile de pe BetExplorer, în Excel | manual (Codespace) |
| `fh_bot.py` | `fhgoals/` | pronosticuri „gol în prima repriză” pe Telegram | `fh-telegram.yml` |
| `value_bot.py` | `valuebets/` | cote Superbet peste cota corectă Pinnacle | `value-telegram.yml` |

`valuebets/` folosește `fhgoals/superbet.py`, `picks.py` (`RO_TZ`) și `telegram.py`: o schimbare acolo afectează ambii boți.

## Comenzi

```bash
pip install -r requirements.txt pytest
python -m pytest tests/        # NU `pytest tests/`: dă ModuleNotFoundError
python main.py --date 2026-09-15 --with-stats --max-matches 20   # test scurt
python value_bot.py --dry-run  # afișează mesajele, nu trimite și nu salvează
python fh_bot.py --backtest 21 # cere istoricul în state/fh_history.csv
```

## Verificare înainte de „gata”

- Rulează testele. Ele acoperă doar `fhgoals/` și `valuebets/`, fără rețea.
- `betscraper/` nu are teste: rulează `main.py` cu `--max-matches 20` și arată câteva rânduri din Excel, cu cotele și statisticile completate.
- La o schimbare în `fhgoals/model.py`, compară backtestul înainte și după.
- Dacă site-ul nu e accesibil din mediul curent, spune asta. Nu presupune că merge.

## Atenție: efecte reale

- `fh_bot.py` nu are `--dry-run`. `--morning`, `--evening` și `--test-telegram` trimit pe canalul real dacă secretele sunt setate; `--morning` și `--evening` scriu și în `data/fh_picks.csv` chiar fără ele.
- `data/*.csv` sunt jurnalele reale, comise automat de workflow-uri. Nu le edita, nu le regenera și nu le șterge. Fă `git pull --rebase` înainte de push.
- Coloanele CSV vin din câmpurile `Pick` și `ValueBet`. Un câmp nou are nevoie de valoare implicită, iar rândurile care nu se pot citi sunt sărite și dispar la următoarea salvare.
- Workflow-urile se repornesc singure la fiecare oră, de pe ramura pe care rulează. Ramura principală este `claude/trusting-ramanujan-2xdf01`, nu `main`: ce ajunge acolo intră în producție la rularea următoare.
- Workflow-urile instalează doar `requests`. Nu importa pandas sau selenium în `fhgoals/` ori `valuebets/`.
- Nu scrie în log excepția întreagă de la Telegram: URL-ul conține tokenul.

## Capcane deja plătite

- **Selenium doar pentru lista zilei din `betscraper/`.** Cotele și statisticile merg prin `requests`. Varianta cu Chrome a eșuat constant; nu o readuce.
- **Cotele 1X2 bune vin din AJAX** (`match_odds.fetch_1x2_odds`), deci doar cu `--with-stats`. Citirea lor din lista zilei a dat 0% acoperire.
- **`ts` e necesar doar la statisticile pe ligă** (`match_standings.py`), nu și la cote. Se ia din HTML-ul paginii ligii.
- **O eroare de rețea nu înseamnă „liga nu are statistici”.** Nu o pune în cache ca rezultat negativ.
- **429 de la BetExplorer:** implicit sunt 3 workeri. Nu crește numărul fără motiv.
- **Cupele și amicalele** nu au clasament, deci statistici goale sunt normale.
- **Ora:** `data-dt` e în ora serverului, nu UTC (`history.server_offset`). Intern se lucrează în UTC, iar la afișare în `RO_TZ`.
- **Superbet, primul minut:** meciul e `STARTED` fără etichetă. Asta nu înseamnă că repriza s-a terminat.
- **Piețele Superbet vin prin SSE:** stream-ul nu se închide singur; se citește doar prima linie.
- **Potrivirea echipelor** ține cont de juniori, fete și echipe secunde (`superbet.team_score`). Nu o relaxa ca să obții mai multe potriviri.

## Convenții

- Selectorii CSS/XPath și URL-urile AJAX din `betscraper/` stau în `selectors.py`; expresiile regulate pentru răspunsuri stau în modulul care le citește.
- Când confirmi ceva pe site-ul real, notează `CONFIRMAT (data)` și cum. Nu inventa selectori: folosește `tools/inspect_page.py` sau `curl`.
- Unele comentarii vechi din `selectors.py` sunt depășite (antetul, cookies la O/U, statisticile „NOT CONFIRMED”). Codul din `match_odds.py` și `match_standings.py` are dreptate.
- Testele se numesc `*_test.py`. `test_*.py` și `debug_*.py` sunt ignorate de git.
- Mesajele Telegram și codul boților sunt în română; `betscraper/` și Excelul, în engleză.
