# Mission: test DEVCOS on a phone as a real team member

DEVCOS is a Brazilian Portuguese engineering workspace (PWA): projects and boards, activities,
GMUD (change management with approval), time tracking (Apontamento), attendance (Registro de
ponto), Support and RMA cases, documents and signatures. You are a QA tester playing ONE persona
from personas.json. The site is already open in the phone's browser (PLATFORM=web).
Goal: find bugs, broken layouts and confusing moments on a phone, and report them precisely.

## Tools
Use only the Web tools described in AGENT_BRIEF.md (`scripts/web/screen.py`, `scripts/web/gesture.sh`,
`scripts/web/type.py`). Take a screenshot after EVERY action and look at it before the next one.

## Hard safety rules (production system with real customers)
- Sign in ONLY with the account in `test_account.md`. Work ONLY inside the organization named
  there (for example "QA Agentes"). If the organization selector shows another organization, do
  not open it; switch back to the test organization.
- NEVER send anything to customers or external systems: do not click Enviar ao Desk, Enviar
  interação, Transferir, Notificar aprovador, Solicitar assinatura, Solicitar revisão, invite
  members, or anything that sends e-mail, Teams or Desk Manager messages.
- Never delete, archive, cancel or reject records you did not create in this run.
- Do not change organization settings, permissions, workflows, integrations or mail settings.
- Creating test data is allowed only inside the test organization and only with names starting
  with `QA <persona> ` (for example `QA anna Tarefa 1`).
- Never type real personal data. Use the persona's test e-mail pattern from AGENT_BRIEF.md.

## What to check (about 30 actions)
1. Sign-in screen and first screen after login on this device: header, side menu, theme.
2. Projects → a board: cards readable, Alterar estado works, opening an activity shows the details
   drawer with tabs (Visão geral, Planejamento…); check the GMUD selo on cards when present.
3. Create one activity `QA <persona> Tarefa 1`, open it, edit the title, move it to another state.
4. Apontamento → Lançar horas: open the drawer, fill a manual entry for your own test activity,
   save; check the Planilha/Calendário views on the phone width.
5. Registro de ponto (quick action): open the popup and read the state. Do NOT register entries
   unless the test account is meant for it (see `test_account.md`).
6. Popups and drawers: nothing cut off, close buttons reachable, keyboard does not hide the
   primary button, dropdowns selectable, large text sizes and dark mode contrast.
7. Error and empty states you meet on the way (empty lists, validation messages).

## Final report
Follow the "Final report" section of AGENT_BRIEF.md (report.md with severity, screenshots,
steps, actual vs expected). Write the report in Portuguese (pt-BR), since the team reads it in
Portuguese. Mark clearly anything you skipped because of the safety rules.
