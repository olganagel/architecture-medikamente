|**Данные**|**Примеры**|**В чем необходимость защиты**|**Инструменты защиты**|
| :-: | :- | :- | :- |
|Персональные данные (PII)|ФИО, телефон, email, паспортные данные|Защита от утечек, соответствие ФЗ-152, GDPR. Риск: штрафы, репутационные потери|REST: AES-256 (PostgreSQL TDE, LUKS для дисков), in transit: TLS 1.3 (HTTPS, VPN), маскирование: Hashicorp Vault|
|Медицинские данные (PHI)|Диагнозы, анализы, назначения|Защита врачебной тайны (ст. 13 ФЗ-323). Риск: судебные иски|REST: AES-256 + RBAC (PostgreSQL), in transit: Mutual TLS (mTLS) для API, Apache Kafka + ELK|
|Финансовые данные|Платежи, реквизиты, договоры|Соответствие PCI DSS. Риск: блокировка платежей|REST: Tokenization (1С + Vault), in transit: TLS + HSM для ККМ, Контроль: SIEM (Splunk)|
|Учетные данные|Логины, пароли, токены доступа|Защита от взлома (Brute Force, Credential Stuffing)|REST: bcrypt/scrypt (IAM), in transit: OAuth 2.0 + JWT, MFA: Google Authenticator|
|Метаданные|Время записи, ID доктора|Минимизация рисков деанонимизации|REST: Column-level Encryption (PostgreSQL), in transit: IPsec (для внутренних сетей)|
|Аналитические данные|Обезличенная статистика|Предотвращение повторной идентификации| REST: k-Анонимизация (Python Pandas), in transit: Query Encryption (ClickHouse)|
