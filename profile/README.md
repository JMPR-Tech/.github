### Jumper Guard 🛡️

**Conta digital simulada que protege contra golpes no Pix.**

Projeto final do programa **ElasTech**, desenvolvido pela equipe **JMPR-Tech**.

Golpes no Pix acontecem em segundos: um falso parente com número novo pede dinheiro com urgência e, quando a vítima percebe, o dinheiro já saiu. O Jumper Guard analisa cada Pix **antes** de o dinheiro sair da conta.

#### Como funciona

- **Análise de risco com Machine Learning:** um modelo Random Forest treinado pela equipe classifica cada transferência como risco baixo ou alto.
- **Pausa Preventiva:** quando o risco é alto, o Pix fica parado para verificação. O dinheiro continua na conta, e a cliente revisa com calma se aprova ou cancela.
- **Horário de proteção:** a cliente escolhe o horário em que costuma fazer transferências e recebe um aviso a cada Pix fora dele.
- **Assistente virtual com IA:** tira dúvidas sobre Pix e golpes em linguagem simples. Ele orienta, mas nunca executa operações.

```mermaid
flowchart LR
    U[Cliente] --> FE[Frontend<br/>Next.js]
    FE --> BE[Backend<br/>Java + Spring Boot]
    BE --> DB[(PostgreSQL)]
    BE --> ML[API de ML<br/>Python + FastAPI]
    BE --> AI[Assistente<br/>Spring AI + Groq]
```

#### Repositórios

| Repositório | O que é | Tecnologias |
|---|---|---|
| [jmpr-backend](https://github.com/JMPR-Tech/jmpr-backend) | API principal: clientes, contas, depósitos, Pix com análise de risco, extrato e assistente | Java 21, Spring Boot, JPA, PostgreSQL, Spring AI |
| [jmpr-ml](https://github.com/JMPR-Tech/jmpr-ml) | API que carrega o modelo treinado e classifica o risco de cada Pix | Python, FastAPI, scikit-learn, pandas |
| [jmpr-frontend](https://github.com/JMPR-Tech/jmpr-frontend) | Telas da cliente: cadastro, conta, Pix, extrato, segurança e assistente | Next.js, React, TypeScript, Tailwind CSS |
| [jmpr-docs](https://github.com/JMPR-Tech/jmpr-docs) | Visão geral, arquitetura e regras de negócio | — |

#### Em produção

| Serviço | Endereço |
|---|---|
| Aplicação web | https://jmpr-frontend.vercel.app |
| Backend (Swagger) | https://jumperguard-backend.onrender.com/swagger-ui/index.html |
| API de ML (Swagger) | https://jumperguard-ml.onrender.com/docs |

Os serviços ficam no plano gratuito do Render: o primeiro acesso depois de um tempo sem uso pode levar até um minuto.

#### Equipe

[@KamzMello](https://github.com/KamzMello) · [@Maria-Eduarda-silva18](https://github.com/Maria-Eduarda-silva18) · [@mdouracyfreire](https://github.com/mdouracyfreire) · [@Milly56](https://github.com/Milly56) · [@pamelaprpn](https://github.com/pamelaprpn) · [@raffashefc](https://github.com/raffashefc)

<sub>Projeto acadêmico com dados fictícios. Nenhum dinheiro real é movimentado.</sub>
