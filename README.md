<!-- markdownlint-disable MD033 -->

# Stardew Valley Cristão 🐔

![Banner do mod Stardew Valley Cristão](assets/stardewvalleymod.png)

Projeto de `Natália Evelyn`, criado para tornar o jogo `Stardew Valley` mais adaptado para cristãos que preferem uma experiência com referências mais próximas de Jesus Cristo e, ao mesmo tempo, **espalhar Sua mensagem de forma respeitosa, acessível e amorosa**.

Esta adaptação não tem como objetivo atacar, desrespeitar ou excluir qualquer público, grupo ou crença. Baseado no mod `Christian Conversion`, o projeto em PT-BR amplia a proposta original com escolhas autorais da Natália, como a mudança de “Hermit” para **`Discípulo`**, nomes de festivais mais próximos dos feriados conhecidos no Brasil e diálogos com referências bíblicas mais explícitas.

## Sumário 🌾

- [Sobre o projeto](#sobre-o-projeto)
- [Requisitos](#requisitos)
- [Instalação](#instalacao)
- [Principais mudanças](#principais-mudancas)
- [Configuração](#configuracao)
- [Compatibilidade](#compatibilidade)
- [Estrutura do repositório](#estrutura-do-repositorio)
- [Créditos](#creditos)
- [Permissões do mod original](#permissoes-do-mod-original)
- [Observações](#observacoes)
- [Atualizações](#atualizacoes)

<a id="sobre-o-projeto"></a>

## Sobre o projeto 🚜

- **Nome do mod:** `Stardew Valley Cristao`
- **Autora da adaptação PT-BR:** `Natália Evelyn`
- **Versão atual:** `1.0.0`
- **Tipo:** content pack para `Pathoschild.ContentPatcher`
- **ID único:** `NataliaEvelyn.StardewValleyCristao`

<a id="requisitos"></a>

## Requisitos 🧺

Para usar este mod, você precisa ter instalado:

- `Stardew Valley` compatível com sua instalação do `SMAPI`;
- `SMAPI` `4.0.0` ou superior;
- `Content Patcher` `2.9.0` ou superior.

<a id="instalacao"></a>

## Instalação 🏡

1. Instale o `SMAPI`.
2. Instale o mod `Content Patcher`.
3. Baixe ou clone este repositório.
4. Coloque a pasta `StardewValleyCristao` dentro da pasta `Mods` do seu `Stardew Valley`.
5. Inicie o jogo pelo `SMAPI`.
6. Se quiser, depois da primeira execução, ajuste o `config.json` para ativar apenas as partes do mod que você deseja usar.

Estrutura esperada:

```text
Stardew Valley/Mods/StardewValleyCristao/
├── manifest.json
├── content.json
├── config.json
└── assets/
```

<a id="principais-mudancas"></a>

## Principais mudanças 🌻

O arquivo `content.json` organiza as alterações em quatro grupos configuráveis.

### 1. Símbolos cristãos 🌿

Quando `Christian symbols = Yes`, o mod altera elementos visuais para substituir símbolos e detalhes temáticos por referências cristãs.

Incluindo:

- altar/santuário;
- cruzes em interiores e sprites;
- lápides e variações sazonais;
- camiseta temática;
- elementos visuais em minigames, cursores e craftables.

### 2. Discípulo de Jesus no lugar do Mago 🐑

Quando `Wizard becomes friendly Christian Hermit = Yes`, o personagem `Wizard` é reinterpretado nesta adaptação como **`Discípulo`**. A ideia de trocar “Eremita” por “Discípulo” como tradução principal, foi para destacar de forma mais direta a identidade cristã do personagem dentro da proposta do mod.

Essa parte inclui:

- sprite e retrato do personagem;
- novo nome exibido;
- falas, cartas e ordens especiais;
- eventos da torre, esgoto, ferrovia e festivais;
- aparência da casa/torre em diferentes estações.

Essa parte também inclui dois novos arquivos PNG criados pela Natália: `hermitHouseFaith.png` e `hermitShadow.png`.

### 3. Mudanças de diálogo e textos 🥕

Quando `Dialogue changes = Yes`, o mod altera textos do jogo, como:

- descrições de itens e craftables;
- cartas e pedidos;
- falas de NPCs;
- trechos de eventos;
- textos de localização;
- conteúdos com referências bíblicas em português.

Além da adaptação temática principal, a Natália também expandiu o conteúdo com escolhas próprias, como:

- referências bíblicas explícitas em vários diálogos;
- textos com linguagem mais natural em PT-BR;
- adaptações mais diretamente ligadas a Jesus Cristo;
- reformulações que preservam o sentido do jogo, mas tornam a leitura mais confortável para o público-alvo do projeto.

### 4. Renomeação de festivais 🍂

Quando `Festival name changes = Yes`, o mod altera nomes e textos de festivais.

Nesta adaptação, a Natália também preferiu usar nomes mais próximos dos feriados conhecidos no Brasil, como:

- `fall27` → `Halloween`;
- `winter25` → `Natal`;
- `spring13` → `Páscoa`.

Também há ajustes em falas, cartas, árvores de Natal, programa de TV e outros textos relacionados a esses eventos.

<a id="configuracao"></a>

## Configuração 🌱

O arquivo `config.json` controla quais grupos de alterações ficam ativos. Por padrão, tudo vem habilitado:

```json
{
  "Christian symbols": "Yes",
  "Wizard becomes friendly Christian Hermit": "Yes",
  "Dialogue changes": "Yes",
  "Festival name changes": "Yes"
}
```

Valores aceitos:

- `Yes`
- `No`

Se quiser desativar um conjunto específico de mudanças, edite o `config.json` e troque o valor correspondente para `No`.

<a id="compatibilidade"></a>

## Compatibilidade 🐄

- O mod foi pensado para funcionar com outros mods do jogo.
- Mods como `Seasonal Cute Characters` ou similares podem exigir ajustes próprios para que o sprite e o retrato do personagem apareçam corretamente.
- Como este pack altera eventos, diálogos, nomes de festivais, sprites e retratos, conflitos podem surgir com outros mods que editem os mesmos `Target` do `Content Patcher`.

<a id="estrutura-do-repositorio"></a>

## Estrutura do repositório 🌾

- `manifest.json`: metadados do mod e dependências;
- `content.json`: regras do `Content Patcher`;
- `config.json`: configurações padrão do pack;
- `assets/`: imagens usadas nas substituições e sobreposições.

<a id="creditos"></a>

## Créditos 🐓

- **Projeto, adaptação PT-BR e expansões autorais:** `Natália Evelyn`
- **Mod original que serviu de base:** `Christian Conversion`, de `p0sTpWnEd`
- **Framework utilizado:** `Pathoschild.ContentPatcher`

<a id="permissoes-do-mod-original"></a>

## Permissões do mod original 🧑‍🌾

Com base na página original do mod no Nexus:

- o upload em outros sites é permitido, desde que o criador do arquivo original seja creditado;
- modificações, correções e melhorias podem ser publicadas sem necessidade de permissão prévia;
- conversões para outros jogos também são permitidas, com crédito ao autor original;
- os assets do arquivo podem ser usados sem permissão e sem crédito, mas não podem ser usados em arquivos ou mods vendidos por dinheiro;
- o mod original aceita `Donation Points`.

<a id="observacoes"></a>

## Observações 🍃

- Este projeto é um pack de conteúdo e depende do ecossistema de mods do `SMAPI`.
- O foco do pacote é a adaptação temática e textual; ele não adiciona código compilado próprio.
- O arquivo `content.json` foi reorganizado para manter blocos de alteração semelhantes mais próximos entre si; ao editar o pack, prefira preservar esse agrupamento.
- Caso o jogo ou o `Content Patcher` recebam mudanças estruturais futuras, pode ser necessário revisar os `Target`, `Entries` e `Fields` definidos em `content.json`.

<a id="atualizacoes"></a>

## Atualizações 🚜

O `manifest.json` aponta para atualizações via:

- GitHub: [NatyEvelyn/StardewValleyCristao](https://github.com/NatyEvelyn/StardewValleyCristao)
- Nexus: [Stardew Valley Cristao](https://www.nexusmods.com/stardewvalley/mods/45090)

<!-- markdownlint-enable MD033 -->
