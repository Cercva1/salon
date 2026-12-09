# Salon Appointment Scheduler

An interactive Bash program for booking salon appointments. It lists services, asks for a phone number, creates the customer if they are new, and saves the appointment in PostgreSQL.

Part of the **freeCodeCamp Relational Database certification**, which I completed in June 2026. The other projects: [universe](https://github.com/Cercva1/universe) · [worldcup](https://github.com/Cercva1/worldcup) · [salon](https://github.com/Cercva1/salon) · [periodic_table](https://github.com/Cercva1/periodic_table) · [number_guess](https://github.com/Cercva1/number_guess)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

## Files

- `salon.sh` · the interactive booking script
- `salon.sql` · database dump (`customers`, `services`, `appointments`)

## Run it

```bash
psql -U postgres < salon.sql
./salon.sh
```

## What I practised

- Reading user input in Bash and validating it
- Calling `psql` from a script and using the results
- Inserting related rows across three tables

---

Made by **George Tsertsvadze** · [Portfolio](https://cercva1.github.io) · [LinkedIn](https://www.linkedin.com/in/george-tsertsvadze-9334b8350/)
