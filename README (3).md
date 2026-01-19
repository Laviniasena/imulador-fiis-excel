# Simulador de Investimentos em Fundos Imobiliários (Excel)

Este repositório contém uma planilha **Excel** para simular investimentos em **FIIs (Fundos de Investimento Imobiliário)**. A ferramenta permite testar diferentes cenários de aportes, prazo, dividend yield (DY), valorização da cota e **reinvestimento automático de dividendos**.

## 🎯 Objetivos
- Criar uma ferramenta prática de simulação em Excel.
- Aplicar cálculos financeiros (DY mensal, dividendos, patrimônio acumulado).
- Documentar o processo de forma clara.
- Publicar o material em um repositório público no GitHub.

## 🧩 Como a planilha funciona
A planilha tem **3 abas**:

1. **Inputs**: onde você informa parâmetros da simulação:
   - Investimento inicial (R$)
   - Aporte mensal (R$)
   - Preço por cota (R$)
   - DY mensal (%)
   - Crescimento anual de DY (%)
   - Valorização anual da cota (%)
   - Meses de investimento
   - Reinvestir dividendos? (Sim/Não)

2. **Calculos**: acompanha mês a mês:
   - Evolução do **preço por cota** usando a taxa anual (convertida para mensal com potência 1/12).
   - **Cotas** iniciais, compradas com aporte e por reinvestimento.
   - **Dividendos** do mês: `Cotas Totais × Preço × DY`.
   - **Patrimônio**: `Cotas Finais × Preço`.

3. **Dashboard**: resumo automático com os principais **KPIs**:
   - Horizonte (meses)
   - Total aportado (R$)
   - Cotas ao final
   - Patrimônio ao final (R$)
   - Dividendos no último mês (R$)

> 📌 **Observação**: os dividendos de FIIs, para pessoas físicas no Brasil, são **isentos de IR**. Ganhos de capital na venda de cotas podem ter tributação; esta planilha foca em **acumulação** e **renda** (sem venda), simplificando a modelagem.

## 🧮 Fórmulas principais
- Conversão de taxa anual para mensal (via capitalização composta):
  - Preço: `PrecoMes = PrecoInicial × (1 + ValorizacaoAnual) ^ ((mes-1)/12)`
  - DY: `DYMes = DYInicial × (1 + CrescAnualDY) ^ ((mes-1)/12)`
- Dividendos do mês: `Dividendos = CotasTotais × PrecoMes × DYMês`
- Reinvestimento: se `Sim`, `CotasPorDividendos = Dividendos / PrecoMes`, senão `0`.
- Patrimônio: `CotasFinais × PrecoMes`.

## 🚀 Como usar
1. Abra `Simulador_FIIs.xlsx`.
2. Na aba **Inputs**, ajuste os parâmetros.
3. Vá para **Dashboard** para ver os KPIs.
4. Consulte **Calculos** para o detalhe mês a mês (até 30 anos pré-configurados).

## 🗂️ Estrutura de arquivos
```
/ (raiz)
├─ Simulador_FIIs.xlsx        # Planilha da simulação
└─ README.md                  # Este guia
```

## ✅ Entrega no GitHub
1. Crie um repositório público (ex.: `simulador-fiis-excel`).
2. Envie os arquivos `Simulador_FIIs.xlsx` e `README.md`.
3. (Opcional) Adicione uma pasta `/images` com prints das abas.
4. Copie o link do repositório e envie na plataforma DIO em **Entregar Projeto**.

## 🔧 Como replicar/editar
- Você pode alterar estilos, adicionar gráficos no **Dashboard** (ex.: evolução do patrimônio) e incluir outros cenários.
- Para simulações mais avançadas, considere:
  - Aportes variáveis e 13º.
  - Múltiplos FIIs com pesos diferentes.
  - Custos de corretagem e taxas.

## 📄 Licença
Este projeto é educacional. Use e adapte livremente.

---
Gerado automaticamente em 2026-01-19 01:03:21.
