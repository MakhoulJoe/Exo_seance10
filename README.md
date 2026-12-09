# Exo Séance 10 — Odoo

This repository contains Séance 10 work only: the HR answers, the controller and website exercise notes, and the complete `biblio_site` Odoo module.

## Contents

- `answers/seance-10.md` — Séance 10 HR and controller/website notes, including completed exercise and quiz status.
- `biblio_site/` — installable Odoo module for the public books website assignment.

## Website behavior

- `/livres` lists published books and labels each book as **Disponible** or **Tous empruntés**.
- `/livres/<id>` shows the public details of a published book.
- Missing and unpublished books return 404.
- The website main menu includes **Nos livres**.
- Internal notes are never included in public pages.

## Install

Add `biblio_site` to an Odoo 19 addons path, update the Apps list, then install **Médiathèque — site web**. The module depends on Odoo's `website` module.
