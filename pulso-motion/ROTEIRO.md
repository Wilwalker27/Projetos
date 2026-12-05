# Pulso Salvador: motion do pitch (5:00)

O motion tem exatamente 5 minutos, trilha própria e nenhuma legenda. Todo o texto da tela faz parte da animação.

## Como apresentar

- **Pelo navegador:** abra `index.html` (ou o link do artifact) e clique em **Assistir**. O som começa junto com a imagem.
  - `F`: tela cheia.
  - Espaço: pausa e retoma.
  - Setas: volta ou avança 10 segundos.
  - `index.html?t=198` abre direto no painel da Central (3:18).
- **Sem internet:** use o MP4 (1920 x 1080, 30 fps, 5:00 com a trilha). A página precisa de internet para carregar as fontes e os ícones.
- **Teste de som:** a trilha foi mixada a -16 LUFS. Teste o volume na sala antes de começar.

## Linha do tempo

As falas são opcionais, para quem quiser narrar por cima. O vídeo se sustenta sem narração.

| Tempo | Cena | O que aparece | Fala sugerida |
|---|---|---|---|
| 0:00 | Abertura | Linha de pulso, nome e a frase do slide 1 | (silêncio, deixar a batida conduzir) |
| 0:16 | Problema | Seu José, 68 anos, Liberdade; 6h, sozinho na cozinha; o ritmo acelera e falha | "Seu José teve um infarto há 20 dias. Recebeu alta e voltou para casa. Às 6 da manhã, ele está sozinho." |
| 0:35 | Problema | "Depois da alta, o risco volta para casa junto com o paciente" e os três pontos do slide 2 | "Ninguém acompanha. O socorro depende de alguém ligar. E o relógio comum não fala com o SUS." |
| 1:02 | Causa | Internação, alta, casa: o acompanhamento para; 180 min; 1 em cada 3 | "Em Salvador, a mediana entre a dor e o primeiro atendimento é de três horas." |
| 1:34 | Estudo | 701 pontos; 47 acendem; 10 nos primeiros 30 dias; 3.845 altas | "Num estudo com pacientes do SAMU, 47 de 701 tiveram um novo infarto em até um ano. Dez deles no primeiro mês." |
| 2:04 | Frase | Fundo verde: "A cidade que percebe antes de alguém precisar pedir socorro." | (silêncio) |
| 2:16 | Solução | Pulseira pelo SUS ligada à Central 24h; quatro diferenciais; três perfis | "Uma pulseira que a prefeitura entrega pelo SUS, com conexão própria, que pergunta antes de chamar." |
| 2:48 | Pulseira 3D | Gira, abre em camadas, fecha e vira para mostrar os sensores (30 s) | "Botões na borda, barra de luz, conexão 4G e, por baixo, o sensor de batimento e oxigenação." |
| 3:18 | Sistema | Painel da Central (o mesmo do repositório): infarto do Seu José e queda da Dona Maria | "A frequência sobe. A pulseira pergunta. Sem resposta, o SAMU recebe o resumo e a família, o WhatsApp." |
| 4:04 | Triagem | As quatro etapas e "A IA escreve o resumo. As regras clínicas decidem." | "Dona Maria respondeu que está bem, e o alerta fechou sem acionar o SAMU." |
| 4:22 | Impacto | Paciente, rede de saúde e cidade; mapa ilustrativo; piloto de 90 dias | "Propomos um piloto de 90 dias num distrito sanitário, medindo tempo até o atendimento, reinternações e alertas falsos." |
| 4:44 | Fechamento | 12.558 vidas perdidas; "Uma a cada duas horas, em média. E contando." | (silêncio até o fim) |

## Números e de onde vêm

| Número na tela | Fonte | Tipo |
|---|---|---|
| 12.558 óbitos por doenças do aparelho circulatório (CID-10 I00 a I99), residentes em Salvador, 2022 a 2024 | SIM/DATASUS, compilado no CardioBI do repositório (fonte secundária: dadobruto.com) | Dado oficial. Conferir no TabNet antes da banca |
| "Uma a cada duas horas, em média" | 12.558 ÷ 1.096 dias = 11,5 por dia, ou um a cada 2h05 | Conta feita sobre o dado oficial |
| 180 min entre a dor e o primeiro atendimento (mediana) | Registro RESISST, Filgueiras Filho et al., JAHA 2018 | Estudo publicado |
| 1 em cada 3 mortes por infarto fora do hospital (36,9%, 2007 a 2016) | Arquivos Brasileiros de Cardiologia, 2021 | Estudo publicado |
| 47 de 701 com novo infarto em até 1 ano; 10 nos primeiros 30 dias | PERSISST, Machado 2025, Escola Bahiana (pacientes do SAMU de Salvador e RMS, 2019 a 2023) | Estudo publicado (dissertação) |
| 3.845 altas de adultos após infarto ou insuficiência cardíaca | SIH/SUS, autorizações de 2025, Salvador e RMS (altas por cura, melhora ou com retorno previsto) | Dado oficial |
| Bateria de 5 a 7 dias | Meta de projeto | Hipótese |
| Mapa de alertas por bairro | Pontos inventados para ilustrar | Ilustração (indicado na tela) |
| José, Maria e Rafael | Cadastro fictício do repositório | Fictício |

O número final **não** diz que essas mortes seriam evitadas pela pulseira, nem que foram pessoas sem acompanhamento depois da alta. Essa ligação não existe em nenhuma base pública. O texto da tela diz só o que o dado sustenta.

## Arquivos

- `index.html`: o motion, autocontido (animação, pulseira em WebGL e trilha sintetizada no navegador).
- O painel da cena 3:18 recria o `painel/` do repositório smartcity com o mesmo design system da SMS, com dados de demonstração e um mapa simplificado no lugar do Leaflet. Não envia mensagens.
