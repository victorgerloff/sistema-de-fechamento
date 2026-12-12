# Sistema de Fechamento — Planet Automotive Group

Fechamento diário e relatório semanal da oficina. Substitui a planilha semanal "Garage", que está travada por senha.

## O que faz

- **Dia:** cada ticket tem um campo "Invoice / Serviço" (nº do invoice, um serviço da lista ou os dois, ex.: `3230 SOC`), quantidade, labor, peças, valor pago e "Unpaid balance", que mostra se o ticket foi 100% pago.
  - **Qtd:** labor e peças são por unidade. Ex.: 3 trocas de óleo SOC $105 = $315; 2 light bulb = 2 × (labor + peça).
  - Tax de 6,25% só sobre as peças.
  - Custo das peças automático, editável: Qtd × (custo fixo do serviço + peças ÷ 1,40).
  - Pagamento em cash, cartão, cheque, in house ou dividido.
  - Também registra as inspeções e as entradas/saídas do caixa.
- **Semana:**
  - lucro da semana, payroll e deduções;
  - número da semana (ISO, a semana começa na segunda);
  - quantos invoices e inspeções;
  - quantas vezes cada serviço foi feito (soma a quantidade de cada ticket);
  - conferência do caixa e resumo por dia.
- **In House:** saldo de cada conta, atrasado das semanas anteriores, pagamentos recebidos e extrato.
- **Exportar:** PDF (dia, semana, in house) e Excel com várias abas.
- **Backup:** download/restauração em JSON e importação das planilhas `.xls` antigas (DAY(1)…DAY(7) + TOTALS).

## Cálculo (igual à planilha antiga)

| Item | Fórmula |
|---|---|
| Tax | Qtd × Peças × 6,25% |
| Total invoice | Qtd × (Labor + Peças) + Tax |
| Custo das peças | Qtd × (custo do serviço (ex.: SOC $95 → $31) + Peças ÷ 1,40) |
| Inspeções | qtd × $35, custo qtd × $12 (fora do total de invoices) |
| Lucro bruto do dia | Total invoices − Custo peças (o tax não é descontado) |
| Lucro da semana | Total invoices + Misc cash in − Custo peças − Tax lançado − Payroll − Deduções |

O tax cobrado nos invoices não é descontado automaticamente: na aba **Semana**, o cartão **Sales tax** recebe as linhas de tax a pagar (como o payroll). O botão **Lançar $…** preenche com o tax cobrado na semana, e a opção "Pago do caixa" tira o valor da conferência do caixa.

Todos os valores (tax, markup, preço e custo da inspeção, catálogo de serviços, contas in house e funcionários) podem ser alterados em **Ajustes**.

## Uso

O app é um site estático (`index.html`), sem build. Para publicar, ative o GitHub Pages: Settings → Pages → branch `main`, pasta `/`.

## Nuvem (acesso do administrador de outro aparelho)

Os dados ficam num Firebase Realtime Database (caminho `/closing`). Só quem entra com email e senha (Firebase Authentication) lê ou grava.

1. Em [console.firebase.google.com](https://console.firebase.google.com), crie um projeto (o plano gratuito Spark basta).
2. **Build → Authentication → Get started → Email/Password → Enable.**
   - Em **Users → Add user**, crie o email e a senha do administrador.
   - Em **Settings → User actions**, desmarque **Enable create (sign-up)**, para ninguém criar conta sozinho.
3. **Build → Realtime Database → Create database** (modo bloqueado). Na aba **Rules**, cole e publique:
   ```json
   { "rules": { "closing": { ".read": "auth != null", ".write": "auth != null" } } }
   ```
4. Em **Project settings → General**, copie a **Web API Key** (se não aparecer, adicione um app Web `</>`). Copie também a URL do banco (`https://….firebaseio.com` ou `….firebasedatabase.app`).
5. No sistema, vá em **Ajustes → Nuvem**, cole a API Key e a URL, clique **Salvar** e entre com o email e a senha.
   - Os dados que já estão no aparelho sobem para a nuvem se ela estiver vazia.
6. Para o outro aparelho, copie o **Link para abrir em outro aparelho** (em Ajustes), abra-o no celular e entre com o mesmo email e senha.

Sem a nuvem configurada, os dados ficam salvos só no aparelho; use o backup JSON.
