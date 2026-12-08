# Fatura Itaú → Google Sheets (Skill para o Claude)

Skill para o [Claude](https://claude.ai) que transforma o PDF da fatura do cartão Itaú em uma planilha no Google Sheets, separando os gastos por pessoa e conferindo tudo com o total da fatura antes de entregar.

## O que ela faz

- Lê o PDF da fatura (layout em duas colunas do Itaú)
- Extrai cada lançamento: data, estabelecimento, valor e quem comprou (titular e adicionais)
- Inclui compras internacionais, IOF, anuidade/estorno e descontos
- Ignora "Compras parceladas - próximas faturas"
- **Confere** o subtotal de cada cartão e a soma geral contra o total da fatura; se não bater, mostra a diferença e pergunta (nunca inventa linha de ajuste)
- Cria a planilha `Fatura Itau AAAA-MM` no Google Drive com as abas **Lançamentos** e **Conferência**
- Não copia número do cartão, CPF, endereço nem código de barras

## Como usar

1. Baixe a pasta `fatura-itau/` (ou o repositório em .zip).
2. No Claude, adicione como skill (Configurações → Capacidades → Skills → enviar o .zip da pasta).
3. Conecte o Google Drive no Claude.
4. Edite a linha **Pessoas** no `SKILL.md` com os nomes como aparecem na sua fatura.
5. Anexe o PDF da fatura no chat e peça: **"FATURA ITAU"**.

## Requisitos

- Claude com skills e execução de código habilitados
- Conector do Google Drive
- PDF da fatura sem senha

## Aviso

Projeto pessoal, sem vínculo com o Itaú. O layout da fatura pode mudar; confira sempre a aba Conferência.

## Licença

MIT
