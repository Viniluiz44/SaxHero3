# SaxFlow — protótipo MIDI

Abra `index.html` em um navegador moderno com internet. O app importa arquivos MIDI, desenha notas e blocos de digitação em uma linha do tempo e oferece reprodução de referência, pausa, reinício e velocidade.

## Observações
- O parser MIDI é carregado pelo jsDelivr; é necessária conexão com a internet.
- O timbre de áudio é um sintetizador simples, não um saxofone real.
- A tabela de digitação é uma aproximação inicial para sax alto em Mi♭. O MIDI é exibido em altura de concerto e a digitação considera a transposição do sax alto (+9 semitons para a nota escrita).
- Antes de usar para estudo sério, a tabela de digitação precisa ser validada nota por nota, incluindo oitavas, acidentes, notas graves/agudas e digitações alternativas.
