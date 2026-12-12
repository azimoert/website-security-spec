# Website Security Specification

[English guide](website-security-spec-en.md) · [Русское руководство](website-security-spec.md)

**Version / Версия:** 1.0.0.29 · **Authors / Авторы:** Philipp Antonov & Codex

## What this guide covers

A practical security specification for website owners, developers and AI assistants. Use it to define security work and check whether it has been done.

> **11 chapters · 147 testable requirements**  
> Each requirement has a permanent ID and an acceptance criterion.

- **Security recommendations:** websites and backends, mobile and desktop apps, integrations and AI bots.
- **[Testing and acceptance](website-security-spec-en.md#sec-11):** plan what to test, decide what counts as a pass and record the evidence. The [acceptance register](website-security-spec-en.md#sec-a) ties each result to the version tested.

Start with the [project profile](website-security-spec-en.md#sec-0-2) and [MAP](website-security-spec-en.md#sec-1), then choose the chapters and checks relevant to your project.

### Using it with an AI assistant

Attach the Markdown file in your preferred language and briefly describe your project, its user roles, data and integrations. Ask the assistant to start with the contents, project profile and MAP, read only the relevant chapters and references, and return requirement IDs, missing information and checks that need human review. Keep passwords, keys and real customer data out of the prompt.

## Что есть в руководстве

Практическое ТЗ для владельцев сайтов, разработчиков и ИИ-помощников. Оно помогает поставить задачи по безопасности и проверить, что они выполнены.

> **11 глав · 147 проверяемых требований**  
> У каждого требования есть постоянный ID и критерий приёмки.

- **Рекомендации по защите:** сайты и серверная часть, мобильные и настольные приложения, интеграции и ИИ-боты.
- **[Методика тестирования и приёмки](website-security-spec.md#sec-11):** как составить план проверок, определить, что считать успешным результатом, и зафиксировать подтверждения. [Журнал приёмки](website-security-spec.md#sec-a) связывает результаты с версией проекта, на которой их получили.

Начните с [паспорта проекта](website-security-spec.md#sec-0-2) и главы [MAP](website-security-spec.md#sec-1), затем выберите подходящие главы и проверки.

### Как использовать с ИИ

Приложите один Markdown-файл на нужном языке и кратко опишите проект: что это за сайт, какие есть роли, данные и интеграции. Например:

> Используй файл как ТЗ. Начни с оглавления, паспорта проекта и MAP. Выбери главы по моей задаче и прочитай только их и нужные ссылки. Верни применимые требования с их ID, недостающие сведения и список того, что нужно проверить вручную. Не отмечай требования выполненными без подтверждения.

Не прикладывайте пароли, ключи или реальные клиентские данные.

## License / Лицензия

The original documentation is licensed under [Creative Commons Attribution 4.0 International](LICENSE) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). You may share, adapt and use it commercially. When sharing, credit Philipp Antonov & Codex, link to the license and indicate any changes. Third-party materials remain subject to their own terms.

Авторская документация доступна по [CC BY 4.0](LICENSE). Её можно копировать, адаптировать и использовать коммерчески. При распространении укажите Philipp Antonov & Codex, дайте ссылку на лицензию и отметьте изменения. У сторонних материалов остаются собственные условия использования.
