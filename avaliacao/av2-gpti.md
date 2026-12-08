# AV2 de GPTI

Repositório: https://github.com/madinni/SaveStateMarket

A nota abaixo soma os três relatórios e o termo de encerramento. A nota é do grupo.

O link do Teams aponta a pasta `[GERÊNCIA DE TI]` na `main`. O Report 1 corrigido aqui é o artefato 06. Os arquivos `Status_Report_01.md`, `Status_Report_02.md` e `Status_Report_03.md` são os relatórios numerados do grupo. O artefato 07 é o acompanhamento do marco 2 citado pelo Report 2.

| Aluno | Nota |
| --- | ---: |
| Maria Clara Mousinho de Salles | 52/100 |
| Letícia Mendonça dos Santos | 52/100 |
| Gustavo Andrade de Souza | 52/100 |
| Rafael Barrionuevo de Souza | 52/100 |

| Relatório | Arquivo | Nota |
| --- | --- | ---: |
| Status Report 1 | `[GERÊNCIA DE TI]/06_Relatorio_de_Verificacao_de_Escopo_Marco_1.md` | 22/25 |
| Status Report 2 | `[GERÊNCIA DE TI]/Status_Report_02.md`, com o artefato 07 | 11/25 |
| Status Report 3 | `[GERÊNCIA DE TI]/Status_Report_03.md` | 4/25 |
| Termo de encerramento | `[GERÊNCIA DE TI]/08_Relatorio_de_Encerramento_do_Projeto.md` | 15/25 |

## Status Report 1 — 22/25

**O que custou pontos.** Escopo do marco 1, 2 pontos. A seção 3 confronta cada pacote com o critério do dicionário e cita o arquivo de código, mas não registra o teste feito pela gerência: que telas foram abertas, com que dados, o que aconteceu. A seção 1 só diz que a GPTI "executa o software localmente". Também não há defeito de qualidade observado ao usar o sistema nem comparação com a correção da PSW. O certo seria uma linha por pacote com o passo executado e o resultado visto, por exemplo "4.6.2: aceitei a oferta X com o usuário Y; o status mudou para ACCEPTED, mas nenhum registro apareceu em `/orders`".

Requisitos, 1 ponto. A matriz da seção 4 fecha requisitos inteiros como "Atendido" já no marco 1: RF01, RF04, RF06 e todos os RNF01 a RNF06. Até RNF03 aparece como atendido com "Armazenamento funcional em texto plano". No marco 1 o requisito não se fecha, porque o marco 2 ainda muda o que foi feito (as senhas passaram a bcrypt depois). O certo seria marcar o que o marco 1 entregou do requisito e deixar o requisito aberto.

**O que ficou bom.** A recomendação de aceite condicional vem com quatro fatos concretos (seção 2), as questões ISS-01 a ISS-06 têm responsável e prazo, e o chat, a reputação e os tickets foram registrados como escopo não autorizado (CR-01 a CR-03). A seção 7 pede decisões ao patrocinador com prazo até 12/10/2026.

**Para melhorar.** O "commit de corte `bd8f3a8a`" citado no cabeçalho não aparece no histórico da `main`. Citem um commit que o leitor consiga abrir.

## Status Report 2 — 11/25

**O que custou pontos.** Escopo de novo, 1 ponto. O artefato 07, seção 3, dá o status de cada pacote, mas na data de 16/11 (commit `c0ccdc3`), não no corte de 02/11 do Report 2. Falta o confronto entre o que estava planejado até 02/11 e o que estava pronto nessa data.

Prazo, 4 pontos. A seção 3 do artefato 07 traz ID, nome e status de cada pacote. Faltam responsável, datas planejadas e reais, horas restantes, motivo de cada atraso, caminho crítico e a data prevista do marco 2. O certo seria uma tabela por pacote com essas colunas e uma linha dizendo quais pacotes formam o caminho crítico até o marco 2.

Custo, 6 pontos. O valor planejado tem origem (420 h × R$ 50) e o custo real vem da soma das horas por pessoa. O valor agregado não foi calculado. O `Status_Report_02.md` usa R$ 19.000 por "~90% do escopo do MVP consolidado". O artefato 07, seção 6.5, item 3, usa EV = R$ 24.500 por "100% do escopo físico do MVP concluído", igual ao PV e ao BAC. Os dois números são um percentual do projeto inteiro aplicado ao orçamento. Eles não dizem que pacote gerou valor. O valor agregado se calcula por atividade. Cada pacote da EAP tem suas horas planejadas, e vale uma única regra para o projeto todo. Na 0/100, o pacote soma horas × R$ 50 só quando cumpre o critério do dicionário. Na 50/50, soma metade ao começar e metade ao terminar. O EV é a soma dos pacotes. A tabela de vocês mostra por que os 100% não fecham. Na seção 3 do artefato 07, o pacote 1.3 está "Em andamento 85%" e o 5.6 "Em andamento 70%". Na 0/100 esses pacotes valem zero, e na 50/50 valem metade, então o EV não pode ser 100%. Além disso, as horas dos pacotes somam 395 h, e o BAC usado é 490 h. EV igual ao BAC exigiria que os pacotes somassem o BAC. Sem EV calculado, o IDC de 2,86, o IDP de 1,00 e a ENT de R$ 8.575 (BAC/IDC, sem premissa) não se sustentam. Faltam também o EPT e a frase dizendo que as horas até a AV1 entram como planejadas.

Recursos, 1 ponto. Há hora por pessoa, separada entre PSW e GPTI (seção 4 do Report 2; seções 6.1 a 6.5 do artefato 07). Falta dizer se as horas restantes de cada um cabem até o marco 2.

Decisão, 2 pontos. A seção 6 lista próximos passos, mas sem responsável e sem prazo. Não há questão ou mudança aberta com dono, data e impacto, nem opção com efeito em horas. O certo seria, por exemplo: "Área administrativa fora da EAP: opção A, incluir por solicitação de mudança (+X h); opção B, adiar. Decisão do patrocinador até dd/mm. Responsável: Fulano."

**O que ficou bom.** As horas da PSW estão detalhadas por data, atividade e pacote da EAP (seções 6.1 a 6.3 do artefato 07), com commits que confirmam o trabalho. O fechamento de ISS-01 a ISS-06 cita a solução e o arquivo.

**Para melhorar.** A tabela de PV da seção 6 do artefato 07 põe o Report 2 "até 24/10/2026" e o marco 2 "até 02/11/2026", enquanto o Report 2 tem data de status 02/11 e o Report 3, 16/11. Usem as mesmas datas em todos os documentos.

## Status Report 3 — 4/25

Data de status 16/11/2026, período das semanas 13 e 14.

**O que custou pontos.** Escopo, prazo e custo, 3 pontos. A seção 3 repete o valor agregado do jeito do Report 2: EV = R$ 24.500 por "100% das entregas do MVP", sem conta por pacote. A qualidade observada na verificação não aparece. As imagens da pasta `Feedbacks`, subidas no mesmo commit do Report 3 (por exemplo "chat sumindo ao aceitar a proposta.png" e "erros do campo só aparecem no console.jpeg"), não são citadas. Área administrativa, reembolsos e auditoria foram entregues (seção 2.2) sem estar na EAP e sem mudança registrada com motivo, impacto e pedido ao patrocinador.

Partes interessadas, 6 pontos. Não há seção. A aula pediu, para cada pessoa, inclusive a gerência, o engajamento planejado e o atual, com evidência, e um plano de ação com prova de execução quando alguém está ausente. Sem commit, a pessoa está fora. Um exemplo mínimo aceitável:

| Pessoa | Planejado | Atual | Evidência | Ação |
| --- | --- | --- | --- | --- |
| Integrante X (GPTI) | Apoiador | Apoiador | commits de dd/mm e dd/mm | — |
| Integrante Y (PSW) | Apoiador | Neutro | último commit em dd/mm | conversa em dd/mm, tarefa Z com prazo dd/mm; commit de dd/mm comprova |
| Patrocinador | Apoiador | Apoiador | resposta à decisão do Report 1 em dd/mm | — |

Comunicações, 6 pontos. O relatório cita uma "Reunião síncrona da equipe em 16/11" (seção 2.1) sem ata, e WhatsApp (seção 3.2), que não prova comunicação. A aula pediu o que foi enviado e recebido, para quem e quando, com prova: ata da reunião ou a mensagem enviada. Print de WhatsApp só em último caso e com autorização de todos. Um exemplo mínimo: "16/11, reunião de apuração de horas, presentes A, B, C, D; ata em `atas/2026-11-16.md` com as decisões" e "dd/mm, e-mail ao patrocinador com o Report 2, enviado por A; resposta recebida em dd/mm".

Riscos, 6 pontos. Não há seção. A seção 4 só diz que um integrante fez "mitigação de riscos". A aula pediu a situação de cada risco, a resposta executada e sua eficácia, a reserva consumida e a restante, a situação geral e os riscos novos. Infinitivo ("mitigar") ainda é plano. O plano de vocês (seção 3.8 do artefato 03) já tinha a matéria-prima. Um exemplo mínimo: "Crescimento do escopo (Alta, Gustavo): ocorreu. Chat, reputação, tickets e área administrativa entraram sem solicitação. A resposta 'priorizar MVP' não foi suficiente; a contingência 'cortar RF08–RF10' não foi acionada, por decisão de dd/mm. Reserva de contingência: 48 h, consumidas X h, restam Y h." O mesmo para "Dependência de fontes externas", com o cache do benchmark (commit `9465dc2`) como resposta executada e o efeito observado.

**O que ficou bom.** A seção 4 atualiza as horas de cada pessoa com as atividades do período, e a seção 5 liga cada requisito à entrega da EAP e à evidência no código.

**Para melhorar.** As horas não batem entre os documentos. O `Status_Report_01.md` soma 204 h até o marco 1. O artefato 07 fecha o projeto inteiro em 171,5 h, com só 36 h da gerência no marco 1. Este Report 3 soma 367,5 h. O termo fecha em 179,5 h. Um leitor de fora não sabe qual número é o real. Quando refizerem o apontamento, digam qual número substitui qual, por quê e em que data.

## Termo de encerramento — 15/25

O arquivo está em `[GERÊNCIA DE TI]/08_Relatorio_de_Encerramento_do_Projeto.md`, na `main`. As duas portas passam. As lições estão na seção 4 ("Registro de Lições Aprendidas", lições 1 a 4). O campo de assinatura está na seção 7, "Termo Formal de Encerramento e Aceite do Patrocinador", escrito como uma linha em branco seguida de "**Prof. Dr. Diogo Silveira Mendonça**" e "*Professor / Patrocinador do Projeto — CEFET/RJ*".

São 4 pontos do termo de abertura, 3 das seis áreas, 2 do que ficou de fora, 3 de desempenho e arquivo e 3 de lições.

**O que custou pontos.** Termo de abertura, 1 ponto. A seção 2 usa critérios próprios ("Entrega do Marco 1", "Saneamento da AV1") e marca todos como aprovados. Ficou de fora um critério do termo de abertura (seção 2.8): "Nenhuma funcionalidade de Pós-MVP é adicionada antes da conclusão e validação do fluxo principal". Esse critério não foi cumprido, como o próprio Report 1 registrou em CR-01 a CR-03. O termo deveria dizer isso e explicar a causa.

Seis áreas, 3 pontos. Escopo, tempo e custo estão na seção 3. Qualidade, comunicações e riscos não têm parecer de entregue ou não entregue, com a causa. Faltam o resultado dos testes e dos defeitos, a avaliação do plano de comunicação e o fechamento de cada risco do plano.

O que ficou de fora, 2 pontos. A seção 3.1 diz que o produto "superou o escopo mínimo da EAP" com itens que "figuravam como desejáveis ou evoluções futuras": área administrativa, auditoria, reembolsos, chat e reputação. Escopo feito a mais também precisa de registro, por solicitação de mudança. O UC09 (rastreio) foi atendido só em parte, "sem integração com API de transportadora externa", sem condição nem causa registradas.

Desempenho e arquivo, 2 pontos. A seção 3.3 repete EV = R$ 24.500 por "100% das entregas", sem conta por pacote. A mesma tabela tem duas colunas de realizado, R$ 18.775 e R$ 8.975, sem dizer qual vale.

Lições, 2 pontos. O fato da lição 2 é o próprio número sem medição: "100% do MVP" e IDC de 2,73. Uma lição construída sobre ele não ensina. Na lição 1, o fato atribui ISS-01 a ISS-06 ao `json-server`, mas essas questões eram funções que faltavam (catálogo, benchmark, edição, filtros, pedidos), não falhas de integridade do banco. A causa não explica o fato.

**O que ficou bom.** A lição 4 é a mais útil: o apontamento de horas teve de ser reconstituído no fim, e a ação proposta (registrar horas ao fim de cada entrega ou PR) resolve isso. A seção 6 arquiva o código na `main` e a pasta de gestão, e a seção 7 deixa o campo do patrocinador explícito.

**Para melhorar.** O termo deve listar os riscos do plano encerrados, um a um, e linkar os documentos vivos atualizados no GitHub (EAP, dicionário, plano). Mudança da linha de base, inclusive na forma de contar horas, só entra com solicitação de mudança.
