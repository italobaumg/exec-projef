# Exec — Cálculos judiciais em lote no ProJef Web

O Exec automatiza a etapa repetitiva de preparar demonstrativos de
cálculo em execuções judiciais. A partir de planilhas Excel, a ferramenta
preenche os dados das partes e das parcelas no ProJef Web e salva os
demonstrativos em PDF para revisão.

Antes de gerar cada demonstrativo, a automação confere os critérios
carregados no modelo, a quantidade de parcelas e o valor principal.
Se um item falhar, o lote segue e o resumo final aponta quais arquivos
precisam de atenção.

**Em uso na rotina da advocacia** · Python, Playwright e Excel


## Demonstração com dados fictícios

O Exec processou duas planilhas Excel em lote e salvou os demonstrativos gerados pelo ProJef Web. Os valores abaixo correspondem ao principal informado nas planilhas, antes da atualização monetária.

| Cliente fictício | Parcelas | Valor principal | Entrada | Saída |
| --- | ---: | ---: | --- | --- |
| C | 17 | R$ 6.979,98 | [Planilha Excel](Cliente_C.xlsx) | [Demonstrativo em PDF](Cliente_C.pdf) |
| D | 17 | R$ 8.451,65 | [Planilha Excel](Cliente_D.xlsx) | [Demonstrativo em PDF](Cliente_D.pdf) |

### Resultado da execução em lote

![PowerShell mostrando o resumo da execução com dois PDFs salvos](exec-resumo-lote.png.png)
