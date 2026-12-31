# Glossary

## AML and compliance
- **AML (anti-money laundering):** laws that make financial firms keep criminal money out.
- **KYC (know your customer):** checking who a client is before opening an account.
- **KYB (know your business):** KYC for a company and the people behind it.
- **Sanctions list:** people and companies you are legally barred from dealing with.
- **PEP (politically exposed person):** someone with a prominent public role; legal to serve, higher bribery risk.
- **Adverse media:** news linking a person or company to crime.
- **Screening hit:** an alert that a client's name resembles a listed one.
- **EDD (enhanced due diligence):** extra checks, such as asking where wealth came from.
- **Beneficial owner:** the real person who owns or controls a company (UAE test: 25% or more, or control by other means).
- **Shell company:** a company with little real business, sometimes used to hide its owner.
- **Jurisdiction:** the place whose law applies.
- **Rule pack:** one regulator's rules, stored as config.
- **FATF:** the global body that sets AML standards.
- **UAE CMA / DFSA:** the regulators for the mainland UAE / the DIFC free zone in Dubai.

## Measuring the AI
- **Eval set:** fixed test cases with known answers.
- **False positive:** a clean person wrongly flagged.
- **False negative:** a real match wrongly cleared; the worst failure.
- **Precision:** of the cases flagged as matches, the share that really are.
- **Recall:** of the real matches, the share that was caught.
- **Accuracy:** the share of all answers that are right; misleading when one answer dominates.
- **Taxonomy shape:** a category of hit, such as same name but different date of birth.

## AI and search
- **LLM (large language model):** the AI that reads a case and writes the reasoning.
- **Context:** the text handed to the LLM with each request.
- **Lexical matching:** comparing letters, as rapidfuzz does.
- **Transliteration:** writing a name in another alphabet; Arabic names get many spellings.
- **Abjad:** a script, like Arabic, that leaves most vowels unwritten.
- **Vector:** a list of numbers.
- **Embedding:** a vector that represents a text's meaning; similar meanings sit close together.
- **Embedding model:** the model that turns text into an embedding.
- **Vector (nearest-neighbor) search:** finding the stored vectors closest to a query.
- **pgvector:** the PostgreSQL extension that stores and searches vectors.
- **RAG (retrieval-augmented generation):** search for relevant documents first, then give them to the LLM.
- **Entity resolution:** deciding whether two records are the same real person or company.
- **Multi-hop reasoning:** reaching an answer by joining several facts.

## Engineering
- **RBAC (role-based access control):** permissions assigned by role.
- **Streamlit:** a Python tool for quick, simple web apps.
- **Next.js:** a React framework for production web apps.
- **Smoke test:** a quick check that the basic flow works.
