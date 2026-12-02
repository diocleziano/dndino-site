# Aventura

![Painel da Aventura](../images/adventure/dashboard-pt-BR.jpg){ .img-hero }

A seção **Aventura** é o centro organizacional de uma campanha no DnDino. É aqui que nasce a estrutura principal do seu trabalho: o título da campanha, sua identidade visual, os personagens vinculados, as sessões, os lugares, as imagens compartilhadas, os mapas e os acessos rápidos aos combates.

!!! tip
    Pense no painel principal da aventura como o **quartel-general da campanha**: não é o lugar onde você faz tudo em detalhe, mas o ponto de onde alcança rapidamente todas as áreas realmente operacionais.

Esta página explica o fluxo principal:

- criação de uma nova aventura
- edição e gerenciamento de uma aventura existente
- funcionamento do painel principal da aventura
- relação entre o painel principal e as subpáginas dedicadas

As áreas mais específicas, como **Lugares**, **Mapas conceituais**, **Sessão ao vivo**, **Personagens**, **Imagens** e **Mapas**, serão aprofundadas em páginas próprias.

## Atalhos e personagens vinculados

Toda a linha de uma sessão abre o detalhe para editar título, notas do mestre e, após o encerramento, intervalo. **Voltar à aventura** retorna aqui a partir dos locais; **Voltar ao local** abre o local associado a partir do resumo de combate.

Retirar um personagem do painel não exclui sua ficha geral. Com confirmações ativas, DnDino pede confirmação.

Só o mestre controla a sincronização ao vivo por dispositivo. Quando autorizada, ela é retomada ao reconectar o Hero. Para parear, atualizar fichas e usar o bate-papo, consulte [Conectar o Hero: guia do mestre](hero-sync.md).

## Para que serve uma aventura

No DnDino, uma aventura é o contêiner principal de uma campanha ou de um arco narrativo. Ela reúne, dentro de um mesmo contexto:

- os personagens vinculados à campanha
- os lugares e as missões
- as sessões de texto e as sessões ao vivo
- as imagens compartilhadas
- os mapas associados aos lugares
- os mapas conceituais globais
- os combates que surgem em lugares vinculados à aventura

Assim, a aventura não é apenas uma ficha descritiva, mas o ponto de entrada para toda a parte operacional da campanha.

## Onde criar uma aventura

A criação começa na **lista de aventuras**.

A partir dessa tela você pode:

- criar uma nova aventura com o botão `Nova`
- criar a primeira aventura com o grande botão central `Criar uma aventura`, se o banco de dados ainda estiver vazio
- abrir uma aventura existente clicando na sua linha
- editar uma aventura existente
- clonar uma aventura já criada
- excluir uma aventura

A lista também pode ser ordenada por:

- nome
- data de criação
- última modificação

!!! note
    Quando você ordena por **última modificação**, o DnDino não olha apenas para a ficha da aventura, mas também para a atividade relacionada, como lugares, sessões, personagens de aventura, mapas conceituais e combates.

## Criação de uma nova aventura

Quando você abre o formulário de criação, o DnDino apresenta as informações principais da campanha.

Os campos principais são:

- `Título`
- `Autor`
- `Ambientação`
- `Descrição curta`
- `Estado`

O campo **Estado** usa um controle segmentado e permite indicar se a aventura está:

- não iniciada
- em andamento
- concluída

## Descrição ampliada

Logo abaixo das informações principais, você também encontra uma seção **Descrição** mais ampla.

Essa área serve para registrar uma apresentação mais completa da campanha, por exemplo:

- o tom da aventura
- o contexto narrativo
- os objetivos iniciais
- anotações gerais para o Mestre

A descrição longa não se perde no painel principal: se existir, ela pode ser reaberta rapidamente mais tarde.

## Capa e imagens da aventura

No formulário você pode atribuir uma **capa** à aventura. A capa é usada como imagem representativa da campanha nas telas principais.

Você também pode adicionar imagens na seção **Imagens da aventura**. Essas imagens:

- permanecem vinculadas à aventura
- não pertencem a um lugar específico
- podem ser mostradas rapidamente aos jogadores ou ao Mestre a partir do painel principal

Para cada imagem você pode gerenciar:

- nome de exibição
- visibilidade para `Jogadores`
- visibilidade para `Mestre`

## Edição de uma aventura existente

Quando você abre uma aventura existente para edição, o formulário é o mesmo da criação, mas com uma seção extra: **Redefinir aventura**.

Essa redefinição não apaga a estrutura da campanha, mas zera o estado atual de jogo. Em especial:

- remove todos os personagens de aventura vinculados
- exclui todas as sessões salvas
- devolve lugares e missões ao estado inicial
- coloca NPCs e monstros novamente com PV máximos e sem condições
- reinicia os combates preparados sem apagar sua estrutura

Essa função é útil quando você quer reutilizar a espinha dorsal de uma campanha ou devolver a aventura a um estado limpo sem reconstruí-la do zero.

## Clonagem e exclusão

Na lista de aventuras você também pode:

### Clonar uma aventura

A clonagem cria uma cópia da campanha por meio do serviço interno de duplicação. Isso é útil quando você quer:

- partir de uma estrutura parecida
- reutilizar uma configuração base
- criar uma variante de uma campanha existente

### Excluir uma aventura

Quando você exclui uma aventura, o DnDino remove o registro principal e também inicia a limpeza dos recursos vinculados. Além disso, atualiza as referências dos personagens globais para retirar a ligação com a aventura removida.

## Abrindo o painel principal da aventura

Ao clicar em uma aventura na lista, você entra no seu **painel principal**, que é o verdadeiro centro operacional da campanha.

O painel principal é organizado como uma tela em blocos:

- uma faixa superior com o cabeçalho da aventura
- duas colunas inferiores com cartões dedicados às várias áreas da campanha

A ordem dos painéis pode ser personalizada nas configurações do aplicativo.

## Cabeçalho do painel principal

A parte superior do painel reúne as informações essenciais da aventura:

- capa
- título
- estado
- descrição curta
- ambientação
- autor

Se a aventura também tiver uma descrição longa, aparece um botão dedicado para abri-la em um popover e lê-la sem sair do painel.

A partir daqui você também pode entrar em **Editar** para voltar ao formulário da aventura e atualizar os dados.

## Sessão ao vivo

Em uma página da aventura, abra **Sessão ao vivo** na **barra inferior**, à esquerda do Hero. Clique em **Iniciar** e confirme para começar uma sessão da aventura atual.

Se uma sessão já estiver aberta, o controle continua disponível fora da aventura. Não é possível iniciar uma segunda em paralelo. [Guia da sessão ao vivo](live-session.md#live-session-bottom-bar).

## Os painéis do dashboard

Abaixo do cabeçalho, o dashboard mostra os principais painéis da aventura.

Atualmente eles são:

- `Lugares e Missões`
- `Personagens`
- `Sessões`
- `Imagens`
- `Mapas`
- `Mapas Conceituais`
- `Estatísticas`
- `Metadados`

!!! tip
    Nas configurações, é possível alterar tanto a coluna quanto a ordem dos painéis dentro do painel principal da aventura.

### Lugares e Missões

![Painel Lugares e Missões](../images/en_dashavv_luoghiequest.png){ .img-shot }


Este painel é o ponto de entrada para o dashboard de lugares.

A partir daqui você vê rapidamente:

- número total de lugares
- número total de missões
- número de missões concluídas

Também podem aparecer acessos rápidos para:

- o último lugar útil
- o último combate útil

Ao abrir este cartão você entra na seção que gerencia:

- lugares
- sublugares
- presenças
- imagens de lugar
- mapas
- mapas interativos
- combates vinculados aos lugares

Essa parte será descrita com mais detalhes na página dedicada a **Lugares**.

### Personagens

![Painel Personagens](../images/en_dashavv_personaggi.png){ .img-shot }


O painel **Personagens** mostra os personagens vinculados à campanha.

Aqui você pode:

- ver os personagens de aventura já vinculados
- adicionar novos
- curá-los rapidamente com `Curar tudo`
- abrir o estado contextual deles dentro da campanha

Essa seção não substitui a ficha base do personagem: ela mostra a camada específica da campanha, com estado, PV e condições contextuais.

#### Saúde e presença dos personagens {#character-health-attendance}

No painel, **Vivo**, **Inconsciente** e **Morto** descrevem a saúde e são somente leitura. **Presente/Ausente** é uma seleção separada que não altera PV ou condições. Na preparação do combate, **Adicionar todos** ignora os ausentes, mas você pode incluí-los individualmente. O selo verde **Ao vivo** indica sincronização ativa, não apenas conexão com o Hero.

A diferença entre:

- ficha base
- personagem de aventura
- personagem de lugar
- participante de combate

será aprofundada na página dedicada a **Personagens**.

#### Detalhes dos heróis {#hero-details}

Na lista de heróis, abra **Detalhes**. **Consumíveis** reúne os recursos de classe que podem ser gastos e os espaços de magia. Os dados de vida por classe e os recursos fixos têm seções próprias.

Se um herói inconsciente tiver PV negativos, mas acima do valor negativo dos seus PV máximos, o painel mostra até três sucessos e três falhas registrados no combate em andamento ou pausado. O resumo é somente para consulta e desaparece quando o herói é estabilizado, se recupera ou morre.

### Sessões

![Painel Sessões](../images/en_dashavv_sessioni.png){ .img-shot }


O painel **Sessões** reúne:

- sessões de texto
- sessões ao vivo
- anotações
- resumos
- linha do tempo

A partir daqui você também pode criar uma nova sessão de texto. As sessões funcionam, portanto, como a memória narrativa e operacional da campanha.

Essa área será aprofundada na página dedicada à **Sessão ao vivo** e à gestão de sessões.

<!-- guide-coverage: MOD-014 MOD-028 MOD-029 MOD-030 MOD-065 -->

### Estatísticas da Aventura

![Visão geral das estatísticas da aventura](../images/en_stastisticheavventura_1.png){ .img-shot }
![Gráficos das estatísticas da aventura](../images/en_stastisticheavventura_2.png){ .img-shot }
![Detalhe das estatísticas da aventura](../images/en_stastisticheavventura_3.png){ .img-shot }


O painel **Estatísticas** abre uma janela dedicada à leitura da evolução da campanha.

Essa visão reúne os combates concluídos da aventura, incluindo os que foram terminados fora de uma sessão ao vivo, e organiza tudo em ordem cronológica.

Entre os dados principais você pode encontrar:

- número total de combates
- duração média dos encontros
- duração média das sessões
- tempo médio dos turnos para heróis e Mestre
- inimigos derrotados
- personagens de aventura com mais dano causado
- personagens de aventura com mais dano sofrido

O histórico agrupa combates por **sessão**, com detalhe na mesma janela e retorno às estatísticas. Combates sem sessão ficam separados.

Os gráficos mostram danos causados/recebidos por combate e sessão, número de combates por sessão, duração das sessões e tempo médio dos turnos por sessão ou combate. As vistas por sessão usam a **data de início**: sessões do mesmo dia ficam distintas e as que passam da meia-noite não são divididas.

Para danos escolha **Todos** ou **Por personagem** e alterne séries pela legenda. As cores de cada personagem são consistentes entre gráfico e resumo.

Os valores numéricos podem ser mostrados ou ocultados com o controle dedicado, para escolher entre legibilidade e detalhe. Os gráficos podem ser rolados horizontalmente e têm controles de zoom independentes, para expandir ou comprimir uma leitura sem afetar as outras.

!!! note
    As classificações principais de dano focam nos personagens de aventura. NPCs e monstros continuam importantes em combate, mas nas estatísticas de longo prazo teriam um peso variável demais.

### Imagens

![Painel Imagens](../images/en_dashavv_immagini.png){ .img-shot }


O painel **Imagens** reúne as imagens globais da aventura, ou seja, aquelas que não estão ligadas a um lugar específico.

A partir daqui você pode:

- adicionar imagens
- navegar por elas em páginas
- mostrá-las rapidamente aos jogadores
- mostrá-las rapidamente ao Mestre

Esta é a área certa para todo o material visual “de campanha” que não pertence a um lugar específico.

### Mapas

![Painel Mapas](../images/en_dashavv_mappe.png){ .img-shot }


O painel **Mapas** mostra todos os mapas vinculados aos lugares da aventura.

Os mapas não são adicionados diretamente aqui: eles aparecem no painel principal quando já foram ligados a um lugar.

A partir deste cartão você pode:

- navegar pelos mapas da aventura
- mostrá-los a jogadores ou ao Mestre
- abrir diretamente o mapa interativo relacionado ao lugar, se existir

Essa parte será aprofundada nas páginas dedicadas a **Mapas** e **Mapas interativos**.

### Mapas Conceituais

![Painel Mapas Conceituais](../images/en_dashavv_mappeconcettuali.png){ .img-shot }


O painel **Mapas Conceituais** reúne os mapas globais da aventura.

A partir daqui você pode:

- ver quantos mapas conceituais existem
- abri-los rapidamente
- criar um novo

Os mapas conceituais são úteis para ligar ideias, lugares, personagens e relações narrativas. Eles serão aprofundados na página dedicada.

### Metadados

Se a visualização de metadados estiver ativa nas configurações, também aparece um painel técnico com:

- ID da aventura
- data de criação
- data da última modificação

É uma seção útil principalmente para controle, diagnóstico ou gestão avançada.

## Relação com as subpáginas

A página **Aventura** é uma visão geral. A partir daqui, as páginas filhas aprofundam cada ferramenta operacional específica.

As subpáginas deste guia serão:

- **Lugares e Missões**
- **Mapas Conceituais**
- **Estatísticas da Aventura**
- **Imagens**
- **Mapas**
- **Mapas interativos**
- **Sessão ao vivo**
- **Personagens**

Na prática:

- esta página explica **como uma aventura nasce e como é estruturada** e como o painel principal da aventura é organizado
- as páginas filhas explicam **como cada seção interna é realmente usada**

## Quando usar esta seção

A seção Aventura é o ponto certo quando você quer:

- criar uma nova campanha
- definir a capa, o estado e a descrição da aventura
- retomar o trabalho em uma campanha existente
- entrar no painel principal
- iniciar uma sessão ao vivo
- chegar rapidamente aos lugares, personagens, sessões, imagens e mapas da campanha
- consultar estatísticas e gráficos dos combates concluídos
## Novidades da versão 1.4

O painel da aventura agora inclui gerenciamento centralizado de imagens.

Nesse gerenciador você pode revisar imagens vinculadas à aventura e aos seus locais sem duplicatas, editar o nome exibido, mostrá-las aos jogadores ou ao Mestre, compartilhá-las pelo macOS, ver onde são usadas e ativar ou desativar os marcadores `Mapa interativo` e `Mapa Sombra`.

O painel de mapas também pode filtrar entre todos os mapas, mapas interativos e Mapas Sombra.
