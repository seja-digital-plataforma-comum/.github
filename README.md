# Aplicativos de TV 3.0

## Repositório da EAD Seja Digital — Aplicativos DTV+

Este repositório reúne os códigos-fonte e a documentação técnica dos **Aplicativos de TV 3.0 (DTV+)**, desenvolvidos no âmbito do projeto da EAD Seja Digital.

O acesso a este repositório é **exclusivo aos stakeholders e desenvolvedores envolvidos no Projeto de Aplicativos de TV 3.0**.

O ambiente está organizado em repositórios independentes, cada um dedicado a um componente específico da solução, contemplando seus respectivos códigos-fonte e documentação técnica.

Atualmente, estão disponíveis **27 repositórios**, distribuídos da seguinte forma:

- **26 repositórios da Plataforma Comum**, desenvolvida pela empresa Atlantis.
- **1 repositório do Painel do Produtor**, desenvolvido pela empresa EiTV.

## Repositórios disponíveis

### Painel do Produtor — EiTV

| Repositório | Empresa |
|---|---|
| `Painel-do-Produtor` | EiTV |

### Plataforma Comum — Atlantis

| Repositório | Empresa |
|---|---|
| `PlataformaComum-Doc` | Atlantis |
| `PlataformaComum-Mobile` | Atlantis |
| `PlataformaComum-Infra_local_staging` | Atlantis |
| `PlataformaComum-Templates_Pipelines` | Atlantis |
| `PlataformaComum-Frontend_Producer-Platform-Frontend` | Atlantis |
| `PlataformaComum-Frontend_Common-Platform-Frontend` | Atlantis |
| `PlataformaComum-IA_Search` | Atlantis |
| `PlataformaComum-IA_Recommendation` | Atlantis |
| `PlataformaComum-IA_Moderation` | Atlantis |
| `PlataformaComum-IA_Face-Detector` | Atlantis |
| `PlataformaComum-IA_Data-Analysis` | Atlantis |
| `PlataformaComum-IA_Audio-Transcription` | Atlantis |
| `PlataformaComum-VoD_vod` | Atlantis |
| `PlataformaComum-Backend_Edge-Services_Interactivity-Orchestrator` | Atlantis |
| `PlataformaComum-Backend_SR_Social-Orchestrator` | Atlantis |
| `PlataformaComum-Backend_SR_Perguntas-Comentarios` | Atlantis |
| `PlataformaComum-Backend_SR_opendata-service` | Atlantis |
| `PlataformaComum-Backend_SR_Notifications-Service` | Atlantis |
| `PlataformaComum-Backend_SR_Legislative-Data-Service` | Atlantis |
| `PlataformaComum-Backend_SR_Enquetes` | Atlantis |
| `PlataformaComum-Backend_SR_Enquetes-Streaming-Processor` | Atlantis |
| `PlataformaComum-Backend_SR_Debates-Estruturados` | Atlantis |
| `PlataformaComum-Backend_SR_Chat` | Atlantis |
| `PlataformaComum-Backend_SR_Auth-API` | Atlantis |
| `PlataformaComum-Backend_SR_Accessibility-Service` | Atlantis |
| `PlataformaComum-Backend_SR_Enquete-Integration-Service` | Atlantis |

## Versionamento e identificação de versões

Os repositórios da Plataforma Comum mantidos pela Atlantis utilizam **Tags de Release** para identificar e disponibilizar versões específicas do código-fonte.

Essa convenção se aplica aos repositórios da Atlantis, com exceção do repositório `PlataformaComum-Mobile`.

Cada Tag de Release está associada a um código hexadecimal (por exemplo, `bbe4866`), que corresponde ao identificador do commit utilizado como referência para a versão publicada.

### Como identificar a branch correspondente a uma versão

Para localizar a branch associada a uma determinada versão:

1. Acesse o repositório desejado.
2. Consulte a lista de Tags de Release disponíveis.
3. Identifique a Tag correspondente à versão desejada.
4. Localize o código hexadecimal associado à Tag.
5. Verifique no histórico do repositório o commit correspondente e sua associação com a branch de origem.

**Importante:** o código hexadecimal identifica um commit, não necessariamente uma branch. Como um mesmo commit pode estar presente em mais de uma branch, sua identificação deve ser confirmada pelo histórico do repositório.

### Download de versões

As Tags de Release permitem acessar e baixar diretamente o código-fonte de uma versão específica, garantindo que seja possível recuperar uma referência consistente do código publicado.

### Branch principal

Para facilitar a localização do código-fonte mais recente, vale destacar que a maioria dos repositórios da Plataforma Comum utiliza a branch `stagging` como branch do atual ambiente de produção temporário.

Entretanto, recomenda-se verificar a branch disponível e sua atualização em cada repositório antes de utilizá-la como referência.


## Guia rápido de navegação nos repositórios

Esta seção apresenta as principais orientações para navegar pelos repositórios e localizar os códigos-fonte e versões dos componentes da solução de Aplicativos de TV 3.0.

### 1. Localizar um componente

Os componentes da solução estão organizados em repositórios independentes.

- Para acessar o **Painel do Produtor**, consulte o repositório `Painel-do-Produtor`, mantido pela EiTV.
- Para acessar os componentes da **Plataforma Comum**, consulte os respectivos repositórios com o prefixo `PlataformaComum-`, mantidos pela Atlantis.

Cada repositório possui seu próprio código-fonte, histórico de alterações e documentação técnica.

### 2. Consultar o código-fonte

Após acessar o repositório desejado:

1. Consulte a estrutura de diretórios e arquivos.
2. Identifique os componentes e módulos do projeto.
3. Consulte os arquivos de documentação disponíveis, especialmente os arquivos `README.md`.
4. Verifique a branch selecionada para identificar a versão do código apresentada.

### 3. Identificar uma versão específica

Para consultar uma versão publicada pela Atlantis:

1. Acesse a seção **Tags** do repositório.
2. Localize a Tag correspondente à versão desejada.
3. Consulte o código hexadecimal associado à Tag.
4. Identifique o commit correspondente no histórico do repositório.

O commit representa uma referência exata do código-fonte daquela versão.

### 4. Baixar uma versão

O GitHub permite baixar o código-fonte diretamente pela interface:

1. Acesse o repositório desejado.
2. Selecione a Tag da versão desejada.
3. Clique no botão **Code**.
4. Selecione **Download ZIP**.

O arquivo baixado conterá o código-fonte correspondente à versão selecionada.

### 5. Localizar a versão mais recente

Na maioria dos repositórios da Plataforma Comum, a branch que se encontra em ambiente de produção temporário é a branch `stagging`.

Para consultar o código disponível nessa branch:

1. Acesse o repositório.
2. Verifique o seletor de branches.
3. Selecione `stagging`, quando disponível.
4. Consulte os arquivos e o histórico de commits.

**Atenção:** a branch `main` representa a referência principal de desenvolvimento, não necessariamente a última versão formalmente publicada. Para recuperar uma versão específica, utilize preferencialmente as Tags de Release.

---

**EAD Seja Digital | Projeto Aplicativos de TV 3.0 (DTV+)**
