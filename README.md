# Otimizador de férias e feriados

Abra `dist/index.html`, mantendo os arquivos de `dist` juntos. Informe o mês de início, a duração em dias corridos e, opcionalmente, feriados no formato `AAAA-MM-DD`, separados por vírgulas. São exibidas cinco janelas que maximizam o descanso consecutivo.

O cálculo considera sábado, domingo e os feriados fornecidos como dias livres, com repouso semanal remunerado aos domingos. Exclui inícios em dias livres e nos dois dias anteriores aos feriados informados ou ao repouso semanal, conforme o art. 134, § 3º, da CLT. Informe também feriados próximos ao mês escolhido.

A verificação é parcial: não busca feriados nem considera jornadas diferentes, fracionamento, regras contratuais ou aprovação do empregador. Valide a elegibilidade antes de marcar férias.

HTML, CSS e JavaScript estáticos.

Execute `node --test tests/*.test.js` para verificar as janelas e a validação de datas. A integração com calendários oficiais permanece pendente.
