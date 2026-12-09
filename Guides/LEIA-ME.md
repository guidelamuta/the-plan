# O Plano

**Plano de filmagem para cinema e TV: decupagem, quadro de tiras, calendário, mapa de diárias e relatórios, no formato `.msd`.**

*macOS 14 (Sonoma) ou mais novo · Mac com chip Apple*

O Plano faz o trabalho de plano de filmagem de ponta a ponta: folhas de decupagem com os elementos
de cada cena, o quadro de tiras com diárias e faixas, o calendário, o mapa de diárias (Day Out of
Days), alertas, relatórios e o desenho das tiras. Ele abre e salva planos no formato `.msd` e importa roteiros (`.fdx`) e decupagens
(`.sex`).

O `.msd` salvo pelo O Plano continua no formato padrão, e tudo o que é novo no O Plano fica numa
pasta ao lado dele.

Tudo roda no seu Mac: nenhum arquivo é enviado para fora.

---

## Instalar

1. Abra o `.dmg` e arraste o **The Plan** para a pasta **Applications**. Se já houver uma
   versão lá, escolha **Substituir**.
2. Abra o app. Na primeira vez o macOS bloqueia, porque o app não tem assinatura paga da Apple:
   vá em **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
   Depois disso ele abre normal.

   Ou, de uma vez, pelo Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/The Plan.app"
   ```

O nome do app segue o idioma escolhido: **The Plan** (inglês), **O Plano** (português),
**El Plan** (espanhol); o app troca o próprio nome ao fechar.

## Atualizações

O app procura uma versão nova uma vez por dia. Quando encontra, mostra o que mudou e pergunta se
pode instalar; ele se atualiza e abre de novo sozinho. Para procurar na hora: menu
**O Plano → Verificar atualizações…**. Para ligar ou desligar a procura automática:
**O Plano → Ajustes…** (⌘,).

---

## Como usar

1. **Comece um plano:** **Arquivo → Novo Plano**, ou abra um `.msd` (**Arquivo →
   Abrir…**), ou importe o roteiro (**Arquivo → Importar → Importar Roteiro (.fdx)…** ou
   **Importar Decupagem (.sex)…**). Cada cena vira uma
   folha de decupagem, com os elementos marcados no roteiro.
2. **Folhas de Decupagem:** confira cada cena — cenário, interna/externa, dia/noite, páginas,
   sinopse — e marque os elementos por categoria (elenco, objetos, figurino, veículos…).
3. **Quadro de Tiras:** arraste as tiras para montar a ordem de filmagem, ponha as **quebras de
   diária** (ou use **Quebras Autom.** por páginas ou por tempo) e as **faixas** de aviso. O que fica
   depois da última quebra, e o **Cemitério**, ainda não está agendado.
4. **Calendário:** a data de início, as folgas da semana, feriados e dias de viagem. As diárias caem
   nos dias de trabalho.
5. **Mapa de Diárias:** para cada categoria, quem trabalha em cada dia (S início, W trabalho, F fim,
   H espera…), com os totais.
6. **Conflitos:** a checagem do projeto (veja abaixo).
7. **Relatórios:** os relatórios prontos e os layouts que vieram no `.msd`; **Imprimir / Salvar PDF…**.
8. **Salvar** (⌘S) cria a pasta do projeto (veja abaixo).

**Dicas:** o ⓘ ao lado de um campo ou título explica para que ele serve. Para escondê-los:
**O Plano → Ajustes… → Geral → Mostrar dicas (ⓘ) ao lado dos campos**.

**Aparência:** claro, escuro ou igual ao sistema, em **O Plano → Ajustes… → Geral → Aparência**. As
tiras, o cabeçalho do quadro e as prévias de impressão continuam com as cores do papel.

**PDF claro ou escuro:** na prévia de impressão de um relatório, **Claro (impressão)** para o papel ou
**Escuro (tela)** para ler no computador. A escolha fica guardada em cada plano, por relatório.

**Nascer e pôr do sol:** em **Calendário → Nascer e pôr do sol**, cole as coordenadas do local (de
qualquer mapa) e escolha o fuso; cada dia mostra os horários, calculados no Mac, sem internet.

**Colunas:** arraste o título de uma coluna para movê-la, nas tabelas e no Quadro de Tiras; clique com o
botão direito nos títulos para esconder ou mostrar colunas. No quadro, puxe a borda direita para mudar a largura; a impressão segue.

**Regras do seu país:** em **Conflitos → Regras…** escolha as regras trabalhistas (Brasil, Espanha, Reino Unido
ou SAG-AFTRA, ou as suas, salvas com um nome) para conferir a interjornada e a jornada máxima, estimadas pelos tempos
das tiras; o Conflitos também aponta elenco citado na sinopse e fora da folha e locações sem endereço
(**Conflitos → Locações e Mapas…**).

**O que mudou:** **Arquivo → O que Mudou…** compara o plano aberto com a última versão salva, um backup ou outro
arquivo: tiras que mudaram de diária, folhas novas, removidas ou alteradas, elementos e datas do calendário, em cores.

**Lado a lado:** no O que Mudou, **Lado a Lado** mostra o quadro antigo ao lado do aberto, com as tiras alteradas
marcadas em cores; Próxima Mudança passa por elas.

**Publicar:** **Arquivo → Publicar…** grava os impressos escolhidos como PDF numa pasta: `Current` guarda a versão
mais recente, `Archive` guarda todas as versões com o que mudou e `Publications.txt` lista cada uma com sua nota.
Só os arquivos gravados pelo O Plano são substituídos.

**Roteiro em PDF, escaneado também:** **Arquivo → Importar → Importar Roteiro (PDF)…** transforma um roteiro em PDF em folhas de decupagem: cada cabeçalho de cena dá Int/Ext, cenário e Dia/Noite, os personagens que falam viram elenco, a primeira linha de ação vira a sinopse e a parte da página que cada cena ocupa dá a duração em oitavos. Páginas que são imagem (um roteiro escaneado) são lidas pelo reconhecimento de texto do próprio Mac, no seu computador, sem internet. Cenas marcadas como OMITTED são contadas e deixadas de fora; cabeçalhos de página, marcas de revisão e marcas d'água são ignorados. Confira depois as folhas com o roteiro; um Desfazer desfaz a importação inteira.

**Clima:** no painel lateral do calendário, **Clima → Mostrar a previsão no calendário** (desligado até você ligar) põe o céu, a máxima e a mínima e a chuva de cada dia no calendário. Automática escolhe uma fonte gratuita para o lugar: o serviço meteorológico dos EUA (NWS) nos Estados Unidos, a AEMET na Espanha quando você tem a chave dela, o MET Norway no resto do mundo; Open-Meteo, Met Office e Windy funcionam com a sua própria chave (**Fontes e Chaves…** tem um botão para a página de cadastro de cada site; as chaves ficam nas Chaves do Mac). Dias de previsão ficam num contorno contínuo; dias além da previsão mostram a média dos últimos dez anos da NASA POWER, num contorno tracejado com ≈. Só as coordenadas do lugar são enviadas, e só quando você atualiza. A verificação de Conflitos aponta chuva prevista num dia com cenas externas.

**Locações e Mapas:** **Conflitos → Locações e Mapas…** guarda o endereço de cada locação. Ligue **Usar mapas (Apple Maps)** (desligado até você ligar) e digite a base de onde a equipe sai: **Buscar Todas no Mapa** encontra cada locação, o trajeto de carro desde a base e os três hospitais ou pronto-socorros mais próximos de carro (escolha outro na lista se preferir), num mapa com os dois trajetos. **Rota desde a Base** e **Rota até o Hospital** abrem o caminho no Mapas. Os endereços só vão para a Apple quando você busca; o que foi encontrado fica guardado com o plano. Confira o hospital antes da filmagem: mapas podem estar desatualizados.

**Revisão do roteiro e dicionários:** depois de ler um roteiro (**Importar Roteiro (.fdx)…** ou **(PDF)…**), uma janela de revisão lista os elementos encontrados no texto de cada cena — objetos, veículos, animais, efeitos, figurino, maquiagem, figuração — cada um com o quanto O Plano tem certeza (Certo, Provável, Dúvida), as dúvidas primeiro. Marque o que entra, corrija um nome ou escolha outra categoria, e **Importar** cria as folhas. Personagens que falam são certos; uma palavra só falada, ou escrita em maiúsculas, vem como dúvida. Suas escolhas ensinam o dicionário: **Configurações → Dicionário** mostra suas palavras por categoria (palavras em português, inglês e espanhol vão para a mesma categoria), exporta, compartilha (**Compartilhar…**: Mail, Mensagens, AirDrop) e importa o de outra pessoa sem sobrescrever nada. Palavras em que os dicionários discordam (escolhidas de dois jeitos quase o mesmo número de vezes, ou que outra pessoa pôs em outra categoria) aparecem em **Conflitos para revisar**, com um botão para cada categoria, e vêm como dúvida na próxima revisão. Palavras que são mesmo duas coisas (uma máscara: figurino ou objeto de cena) vêm como dúvida mostrando as duas categorias. O dicionário do app tem mais de quatro mil palavras nos três idiomas, reunidas lendo roteiros. Palavras marcadas com o cadeado (nomes, termos próprios da produção) ficam no projeto e nunca são exportadas. O roteiro nunca sai do seu Mac.

**Revisões do roteiro:** quando chega um novo tratamento do roteiro, **Arquivo → Importar → Importar Revisão do Roteiro…** lê o arquivo (.fdx ou PDF) e o compara com as folhas de decupagem, cena a cena, pelo número da cena: cenas novas, cenas que saíram do roteiro, cabeçalho alterado (interior ou exterior, cenário, dia ou noite), duração e página do roteiro, personagens que passaram a falar ou não falam mais, elementos marcados ou mencionados pela primeira vez e o próprio texto, com as palavras retiradas riscadas em vermelho e as novas em verde. Cada alteração tem sua marca e nada chega ao plano antes de **Aplicar**; **Editar → Desfazer** volta tudo. Uma cena que saiu do roteiro nunca é apagada: a tira vai para o cemitério, marcada como omitida.

**Várias janelas:** qualquer tela abre em janela própria (**Janela → Abrir em Nova Janela**, ou clique com o botão direito na barra lateral), todas mostrando o mesmo plano: o que se muda numa aparece na hora nas outras, **Desfazer** volta a última mudança, venha de qual janela vier, e a tira ou folha selecionada é a mesma em todas. Pedir uma tela que tem janela própria traz essa janela para a frente. **Arrumar Lado a Lado** divide o monitor (lado a lado num monitor largo, uma em cima da outra num menor); **Arrumar para Dois Monitores** põe a janela principal num monitor e as janelas de telas no outro. As janelas deixadas abertas voltam no mesmo lugar ao abrir o app. **Abrir Outro Plano ao Lado…** abre outro projeto, .msd ou backup junto deste como cópia para consulta: nada feito nela é salvo.

**Ordem do Dia:** **Plano → Ordem do Dia…** monta a ordem do dia de cada diária a partir do plano, em blocos que você mostra, esconde e muda de lugar, além de blocos livres seus: cabeçalho, contatos, avisos, nascer e pôr do sol (e o clima, quando ligado), os horários do dia, locações com endereço (e o trajeto da base e o hospital mais próximo, quando os mapas estão ligados), cenas hora a hora com o almoço no lugar certo, chamada do elenco calculada pela primeira cena de cada personagem, figuração, o que cada departamento precisa, a próxima diária e as mudanças desde a última versão. Um horário digitado à mão fica e é marcado; quando o plano sugere outro, ele avisa e oferece. **Emitir Versão** guarda o que a ordem do dia dizia, e a próxima versão marca o que mudou. **Contatos…** lista equipe, elenco (cada um ao lado do personagem), locações, base e hospital, guardados com o projeto e nunca no .msd. **Visualizar e PDF…** imprime ou salva, clara para o papel ou escura para a tela.

**Modelos e montagem da Ordem do Dia:** o menu no alto do editor da Ordem do Dia traz seis modelos prontos: Página Aberta (o que vem primeiro), Mosaico (todos os campos de uma ordem do dia completa, em caixas), Tripé (três colunas no alto: lugares, os horários do dia em destaque, hospital e clima), Holofote (a chamada geral grande no meio), Agenda (o dia como compromissos, para reuniões e testes) e Bolso (uma página compacta). Usar um modelo pergunta antes e se desfaz num passo; os blocos que você criou ficam no fim. **Salvar como Modelo…** guarda os seus (Documentos/The Plan/Call Sheets/). Clique num bloco, na lista ou na página, para escolher o título, o lugar (linha própria, ao lado do anterior ou embaixo dele), a largura, a cor da faixa do título e o estilo (horários lado a lado, em lista ou em destaque; cenas em linha do tempo, da chamada ao fim da diária; contatos largos; locações em uma linha ou a linha de hospitais). As tabelas (cenas, elenco, figuração, departamentos, chamadas por função) usam os campos do programa como colunas, em qualquer ordem, nome e largura, além de colunas suas preenchidas à mão, para todo dia ou só um; as tabelas livres guardam linhas suas. Em **Toda Ordem do Dia**, escolha o visual aberto ou em grade (cada bloco numa caixa) e acrescente logos, que entram ao lado do cabeçalho como blocos de imagem. Na impressão, nenhuma tabela é cortada no meio de uma linha: o bloco passa para a página seguinte.

**Montar a Ordem do Dia como um lego:** a página é uma grade de doze colunas. Arraste um bloco sobre outro: nas bordas laterais ele vai para o lado (até quatro por linha), em cima ou embaixo vai para cima ou para baixo; enquanto arrasta, as colunas aparecem e uma barra mostra onde ele vai cair. A alça na lateral de um bloco selecionado muda a largura em doze avos (as setas ← e → também), e a linha sempre soma doze. O primeiro ou o último bloco de uma linha pode descer várias linhas (**Altura** no inspetor): as linhas de baixo ficam ao lado dele. A altura de cada bloco é automática e cresce com o conteúdo. O bloco **Imagem** (o + da lista) mostra um arquivo, uma imagem do projeto, a foto da locação da diária, o mapa da locação (com os mapas ligados) ou um logo, inteira ou preenchendo o quadro, com altura e legenda; uma diária pode ter a sua própria imagem. Qualquer modelo pronto serve de ponto de partida, e **Salvar como Modelo…** guarda a sua montagem.

**Campos do plano na Ordem do Dia:** o bloco **Campos do Plano** (o + da lista de blocos) mostra qualquer campo do programa: os da produção (título, episódio, número da produção, empresa, direção, produção, 1º AD, UPM, versão do roteiro, preparado por), os da diária (diária N de M, data, versão, páginas, cenas, cenários, locações, nascer e pôr do sol), todos os horários do dia e qualquer categoria de elementos, com os elementos do dia e suas cenas. Campos seus guardam um valor para todo dia que uma diária pode trocar. Mostre-os dois por linha, lado a lado (cada um com sua largura) ou um embaixo do outro.

**Elenco, figuração e tamanho do texto:** as tabelas de elenco e figuração acham suas categorias pelo nome (Elenco, Elenco de Apoio, Figuração e parecidos, em qualquer língua); escolha quais contam em **Todas as Ordens do Dia**, onde o **Tamanho do Texto** (de 100 a 70 %) também faz um dia cheio caber em menos páginas. Cada bloco de Departamentos pode mostrar só as categorias escolhidas. Um elemento em todas as cenas do dia mostra "Todas as cenas" e, quando nenhuma cena está marcada com almoço antes, a faixa do almoço vem depois da última cena. O PDF mantém todo texto e toda linha das tabelas.

**O que vem por aí:** **Ajuda → Roadmap** mostra as próximas etapas d'O Plano e em que pé está cada uma.

## A pasta do projeto

Salvar cria uma pasta com o nome do projeto:

```
Nome/
  Nome.msd          o plano no formato `.msd`
  ThePlan_files/
    project.json    tudo o que o O Plano guarda
    images/         as imagens
```

- O `Nome.msd` é um plano comum no formato `.msd`. Mande só ele para quem usa outro programa.
- Se alguém editar o `.msd` em outro programa, ao abrir o projeto o O Plano aproveita essas
  mudanças e mantém o que só ele guarda (avisa quando isso acontece).
- Abrir um `.msd` solto não mexe nele: o primeiro **Salvar** pergunta onde criar a pasta.
- O nome do projeto aberto fica no alto da janela, e o O Plano reabre o último projeto salvo
  quando é aberto (**Ajustes → Geral** desliga isso). Sem projeto para reabrir, ou se a última
  sessão terminou num plano nunca salvo, aparece a tela de **boas-vindas** com os jeitos de começar
  e a **Produção de Exemplo** para explorar (**O Plano → Tela de Boas-vindas** mostra de novo).

## A pasta do programa

Além de cada projeto, O Plano guarda uma pasta própria, **Documentos/The Plan**:

```
Documentos/The Plan/
  Settings.plist    suas preferências (idioma, aparência, salvamento, backups…)
  Dictionary/       o dicionário da decupagem de roteiro
  Templates/        modelos de plano
  Layouts/          layouts de tiras e de relatórios
  Call Sheets/      modelos de Ordem do Dia
  Backups/          cópias de segurança dos planos
```

Copie essa pasta para outro Mac para levar seu dicionário, modelos, layouts e preferências.
O que só diz respeito a um Mac (posição das janelas, zoom, arquivos recentes) fica nas preferências desse Mac.

## Salvamento e backups

- O **salvamento automático** vem ligado: o plano é salvo sozinho a cada 15 minutos
  (**Ajustes → Salvamento Automático** muda o tempo, pede para perguntar antes ou desliga).
- Os **backups** ficam em **Documentos/The Plan/Backups**, em três camadas, todas ligadas:
  - a cada salvamento, a versão anterior (as últimas 10 por plano);
  - de hora em hora, enquanto houver alterações (as últimas 24);
  - uma versão por dia, a última do dia (30 dias; dá para escolher 7, 14, 30 ou 90).
- **Arquivo → Restaurar de um Backup…** mostra a lista por dia e hora; o escolhido abre como um
  plano novo, sem nome, e o backup em si não muda.

## Tiras e termos

- O **Desenho de Tiras** começa com modelos prontos (a tira de duas linhas do O Plano, que é o
  padrão, uma linha, Clássica e Clássica vertical) e deixa desenhar as suas em **Personalizadas**.
- **Ajustes → Termos e Traduções** muda como os nomes padrão (categorias e outros) aparecem na tela
  e no papel; o arquivo do plano continua com os nomes padrão.
- Os campos entre chaves (no texto da quebra de diária, no cabeçalho do Mapa de Diárias e nos
  relatórios) aparecem no idioma da interface, como `{Diária}` e `{Data de Hoje}`; o arquivo os guarda
  com os nomes que os outros programas conhecem.

## Conflitos

A aba **Conflitos** olha o quadro de tiras ativo e aponta o que merece atenção, em três níveis:
**Erro**, **Atenção** e **Nota**.

- Elemento escalado no dia de um alerta dele (por exemplo, um ator indisponível).
- Tira duas vezes no quadro, número de folha repetido, cena em mais de uma folha.
- Diária vazia, acima do limite de páginas ou de tempo, ou com locações demais.
- Ator que filma à noite e de dia no dia seguinte (confira o descanso).
- Menor de idade em cena noturna.
- Espera longa de um ator entre diárias.
- Folha agendada sem cenário, páginas ou elenco; folha fora das diárias; elemento em nenhuma folha.
- Filmagem depois da data final do calendário.

**Mostrar** leva à folha, à diária ou ao elemento. **Ignorar** tira o item da contagem.
Em **Limites…** você ajusta os limites (páginas e tempo por diária, locações, dias de espera), quais
nomes de dia/noite contam como noite e quais categorias são de menores. Os limites e os itens
ignorados ficam salvos no projeto, na pasta `ThePlan_files/` (o `.msd` não muda).

## Ajuda, problemas e apoio

- **Ajuda → Relatar um Problema…** abre no navegador um relato novo na página do projeto no GitHub,
  já com a versão do app, a do macOS e o idioma. Nada é enviado sem você ver, e nenhum arquivo vai
  junto: não anexe planos nem roteiros, porque eles têm dados privados da produção.
- **Ajuda → O Plano no GitHub** abre a página do projeto (versões, novidades e relatos).
- **Ajuda → Apoiar com um café (Buy Me a Coffee)**: O Plano é e continua gratuito, sem nada
  bloqueado; o apoio é opcional.

## Privacidade

O Plano guarda tudo no seu Mac e não envia nada a quem o fez. Só três coisas passam pela internet, e
só quando você as usa:

- **Mapas** (desligados até você ligar): os endereços que você procura vão para o Apple Maps.
- **Clima** (desligado até você ligar): as coordenadas do local vão para a fonte de clima escolhida;
  a previsão na ordem do dia traz o crédito dessa fonte, como ela pede.
- **Atualizações:** O Plano pergunta ao seu canal de atualizações se há versão nova (sem dados sobre
  você ou seus planos); dá para desligar em **O Plano → Ajustes…**.

## Formato dos arquivos

- Lê e grava planos (`.msd`) e modelos (`.mst`); um `.msd` protegido com senha em outro programa não abre (tire a senha nele antes).
- Os planos salvos guardam os quadros, faixas, cores, layouts de tiras, calendários, categorias e
  imagens.
- O Plano é um programa independente, sem ligação com os fabricantes de outros programas cujos
  formatos de arquivo ele lê, nem endossado por eles.

## Licença

O Plano © 2026 Guilherme Delamuta é software livre sob a Licença Pública Geral Affero GNU (AGPL),
versão 3 (o arquivo `LICENSE`): você pode usar, copiar, modificar e compartilhar, e quem compartilhar
uma versão modificada, ou oferecê-la a outras pessoas pela rede, precisa compartilhar o código-fonte
sob a mesma licença. Não há garantia.
As atualizações automáticas usam o Sparkle (licença MIT; o aviso dele está em **Sobre o Plano**).

## Requisitos

- macOS 14 (Sonoma) ou mais novo.
- Mac com chip Apple.
