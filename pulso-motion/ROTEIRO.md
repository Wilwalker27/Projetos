# Pulso Salvador: motion do pitch (3:30)

O motion dura exatamente 3:30, com trilha própria e sem legendas. Todo o texto que aparece na tela faz parte da animação. O protótipo não aparece no vídeo: a equipe mostra ele ao vivo, na pausa de 2:45.

## Como apresentar

### Pelo navegador (recomendado)

1. Abra `index.html` ou o link do artifact.
2. Clique em **Assistir**. O som começa junto com a imagem.
3. Em **2:45** o vídeo para sozinho no cartão "Agora, ao vivo.". Faça a demonstração da pulseira e da Central de Monitoramento.
4. Ao terminar a demonstração, aperte **espaço**. O anel se completa, o ícone vira play e duas batidas de coração conduzem, em 2 segundos, à cena de impacto. Dali o vídeo segue até o fim.

Atalhos e opções:

- `F`: tela cheia.
- Espaço: pausa e retoma.
- Setas: volta ou avança 10 segundos.
- `index.html?t=160`: começa em 2:40, logo antes da pausa (útil para ensaiar a retomada).
- `index.html?continuo`: desliga a pausa automática.

A página precisa de internet para carregar as fontes e os ícones.

### Pelo MP4 (sem internet)

- O arquivo tem 1920 x 1080, 30 fps e 3:30 com a trilha.
- O MP4 não para sozinho. Quem opera o computador pausa o player quando aparecer "Agora, ao vivo.":
  - o cartão fica na tela de 2:42 a 2:46;
  - o ponto exato da pausa é 2:45, quando o ícone de pausa está completo e a música quase em silêncio.
- Para retomar, dê play: os 2 segundos seguintes são a transição para o impacto.

### Teste de som

A trilha foi mixada a cerca de -15 LUFS. Teste o volume na sala antes de começar.

## Linha do tempo

As falas são opcionais, para quem quiser narrar por cima. O vídeo se sustenta sem narração.

| Tempo | Cena | O que aparece | Fala sugerida |
|---|---|---|---|
| 0:00 | Capa | Linha de pulso, nome do projeto, o que a pulseira faz e a equipe: Eduardo Borges (Gestão da TI), Davi Santiago (Análise e Desenvolvimento de Sistemas), João Anísio e William Rigne (Ciências da Computação) | (silêncio, deixar a batida conduzir) |
| 0:18 | Problema | Seu José, 68 anos, Liberdade. 6h, sozinho na cozinha. O ritmo acelera e falha | "Seu José teve um infarto há 20 dias. Recebeu alta e voltou para casa. Às 6 da manhã, ele está sozinho." |
| 0:37 | Problema | "Depois da alta, o risco volta para casa junto com o paciente" e os três pontos do slide | "Ninguém acompanha. O socorro depende de alguém ligar. E o relógio comum não fala com o SUS." |
| 1:02 | Causa | Internação, alta, casa: o acompanhamento termina na porta do hospital. 15.940 internações (44 por dia). 4.090 mortes em casa (quase 1 em cada 4) | "Em 2025, foram quase 16 mil internações no SUS por doenças do coração e da circulação em Salvador. Na região metropolitana, quase uma em cada quatro dessas mortes aconteceu em casa." |
| 1:32 | Estudo | "Não é só o infarto.": 17.241 mortes por causa. Depois, o ensaio de acompanhamento a distância: 46% contra 26% | "Infarto, AVC, pressão alta, insuficiência cardíaca. E quando o paciente é acompanhado em casa, a volta ao hospital cai de 46 para 26 por cento." |
| 2:00 | Frase | Fundo verde: "A cidade que percebe antes de alguém precisar pedir socorro." | (silêncio) |
| 2:12 | Solução | Pulseira pelo SUS ligada à Central 24h, à família, à unidade de saúde e ao SAMU. Quatro diferenciais e três perfis. "A IA escreve o resumo para o SAMU. As regras clínicas decidem." | "Uma pulseira que a prefeitura entrega pelo SUS, com conexão própria, que pergunta antes de chamar." |
| 2:42 | Pausa | "Agora, ao vivo." Em 2:45 o vídeo para (ou o operador pausa o MP4) | Demonstração ao vivo do protótipo |
| 2:45 a 2:47 | Retomada | O anel se completa, o ícone vira play, duas batidas | (silêncio) |
| 2:47 | Impacto | Paciente, rede de saúde e cidade. Mapa ilustrativo. Piloto de 90 dias | "Propomos um piloto de 90 dias num distrito sanitário, medindo o tempo até o atendimento, as reinternações e os alertas falsos." |
| 3:10 | Fechamento | 12.564 vidas perdidas. "Uma a cada duas horas, em média. E contando." | (silêncio até o fim) |

## Números e de onde vêm

Todos os números vêm do relatório consolidado da equipe (`Relatorio_Hackathon_Cardiovascular_RMS_Consolidado`), que lê os arquivos nacionais do SIM e do SIH/SUS. "Doenças do coração e da circulação" é o capítulo IX da CID-10 (I00 a I99), não só o infarto.

| Número na tela | Fonte | Tipo |
|---|---|---|
| 15.940 internações no SUS por doenças do coração e da circulação, residentes em Salvador, 2025 | SIH/SUS 2025, AIH normal, diagnóstico principal I00 a I99, por residência | Dado oficial. Conta internações, não pessoas |
| "São 44 por dia, em média" | 15.940 ÷ 365 = 43,7 | Conta feita sobre o dado oficial |
| 4.090 mortes em casa, de 17.241, na RMS, 2022 a 2024 | SIM 2022 a 2024, local do óbito: domicílio, residentes nos 13 municípios da RMS | Dado oficial |
| "Quase 1 em cada 4" | 4.090 ÷ 17.241 = 23,7% | Conta feita sobre o dado oficial |
| 17.241 mortes na RMS: infarto 3.343 (I21 e I22), AVC 3.298 (I60 a I64), doenças hipertensivas 2.505 (I10 a I15), insuficiência cardíaca 1.235 (I50) | SIM 2022 a 2024, causa básica, residentes na RMS | Dado oficial |
| Outras do coração e da circulação: 6.860 | 17.241 menos a soma das quatro causas | Conta feita sobre o dado oficial |
| Reinternação por insuficiência cardíaca em 180 dias: 46% no cuidado habitual e 26% com telemedicina (RR 0,56), 127 pacientes, 6 hospitais públicos | "Ensaio brasileiro de telemedicina, 2025", como citado no relatório consolidado | Estudo publicado. Autores e revista a confirmar |
| 12.564 vidas perdidas: óbitos por I00 a I99, residentes em Salvador, 2022 a 2024 | SIM, arquivos nacionais (relatório consolidado) | Dado oficial |
| "Uma a cada duas horas, em média" | 12.564 ÷ 1.096 dias = 11,5 por dia, ou uma a cada 2h06 | Conta feita sobre o dado oficial |
| Mapa de alertas por bairro | Pontos inventados para ilustrar | Ilustração (indicado na tela) |
| Seu José | Personagem fictício, o mesmo paciente de demonstração do protótipo | Fictício |

A versão de 5:00 usava 12.558, de fonte secundária. Esta versão usa 12.564, contado direto nos arquivos do SIM pelo relatório consolidado.

O número final **não** diz que essas mortes seriam evitadas pela pulseira, nem que eram de pessoas sem acompanhamento depois da alta. Essa ligação não existe em nenhuma base pública. O texto da tela diz só o que o dado sustenta. O mesmo vale para o ensaio: ele mediu reinternação em insuficiência cardíaca, não mortes, e a tela diz exatamente isso.

## Arquivos

- `index.html`: o motion, autocontido (animação e trilha sintetizada no navegador).
- `pulso-salvador-motion.mp4`: o mesmo motion renderizado, com a trilha.
