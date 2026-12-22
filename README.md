# Шпаргалка по Python

![Deploy static site](https://github.com/squamigera/site-cicd/actions/workflows/deploy.yml/badge.svg)

Статический сайт с заметками по курсу «Информатика» и списком контрольных работ.

Сайт: https://squamigera.github.io/site-cicd/ 

При каждом push в ветку `main` GitHub Actions:
1. проверяет HTML-разметку всех страниц (html-validate);
2. если ошибок нет — публикует сайт на GitHub Pages.
