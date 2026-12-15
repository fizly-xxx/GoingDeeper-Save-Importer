# Going Deeper: Save Importer

Um mod não oficial para Android que adiciona a possibilidade de importar
mundos exportados de volta para **Going Deeper**.

[**Baixar a versão mais
recente**](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest)
· [Relatar um
problema](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/issues)

**Idiomas:** [English](README.md) · [Русский](README.ru.md) ·
[Português](README.pt.md) · [Español](README.es.md)

------------------------------------------------------------------------

## O que o mod faz

Going Deeper permite exportar mundos, mas não oferece uma opção
integrada para importá-los novamente. Este mod adiciona um seletor de
arquivos ao botão **About**, no menu de configurações do jogo.

### Recursos

-   Importa cópias de segurança dos mundos para os respectivos espaços
    de salvamento.
-   Remove automaticamente o prefixo `gd_save_` adicionado pelo jogo
    durante a exportação.
-   Aceita arquivos cujo nome já esteja no formato interno, sem o
    prefixo.
-   Remove prefixos `gd_save_` repetidos no início do nome do arquivo.
-   Remove espaços no início e no final do nome do arquivo.

## Como importar um mundo

1.  Exporte seu mundo pelo Going Deeper ou copie um backup para o
    dispositivo.
2.  Abra o jogo e entre em **Settings** (Configurações).
3.  Toque em **About**.
4.  Selecione o arquivo de salvamento `.bin` no seletor de arquivos do
    Android. **Não é necessário renomear o arquivo.**
5.  Aguarde a confirmação `Imported: ...`.
6.  Abra o mundo importado pelo menu **Load** do jogo.

O mod grava o salvamento no espaço correspondente. O mundo não é aberto
automaticamente.

### Exemplos de nomes de arquivo

  Tipo de salvamento     Nome exportado            Nome usado pelo jogo
  ---------------------- ------------------------- ----------------------
  Campanha               `gd_save_su_sa_ca.bin`    `su_sa_ca.bin`
  Sobrevivência          `gd_save_su_sa_su.bin`    `su_sa_su.bin`
  Sandbox --- espaço 1   `gd_save_su_sa_sa1.bin`   `su_sa_sa1.bin`
  Sandbox --- espaço 2   `gd_save_su_sa_sa2.bin`   `su_sa_sa2.bin`
  Sandbox --- espaço 3   `gd_save_su_sa_sa3.bin`   `su_sa_sa3.bin`
  Salvamento de missão   `gd_save_su_sa_m?.bin`    `su_sa_m?.bin`

O caractere `?` no nome do arquivo de missão representa o identificador
do espaço específico da missão. Selecione o arquivo com o nome gerado
pelo jogo; não é preciso editá-lo.

Arquivos que já usam o nome interno, sem o prefixo (por exemplo,
`su_sa_ca.bin`), também são aceitos.

> **Importante:** a importação substitui o salvamento existente no
> espaço correspondente. Se quiser manter seu mundo atual, exporte uma
> cópia de segurança antes de importar.

## Instalação

O jogo utiliza a arquitetura Split APKs, por isso o mod é distribuído
como um pacote `.apks`.

1.  Baixe o arquivo `.apks` mais recente em [GitHub
    Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest).
2.  Instale um aplicativo para instalar pacotes split APK, como
    [SAI](https://github.com/Aefyr/SAI) ou [App
    Manager](https://github.com/MuntashirAkon/AppManager).
3.  Abra o instalador, selecione o pacote `.apks` baixado e conclua a
    instalação.
4.  Abra Going Deeper e siga as etapas de importação acima.

## Compatibilidade

-   Plataforma: Android
-   Versão do jogo: **Going Deeper 0.9.1** (versão publicada mais
    recente)
-   Formato do pacote: `.apks` (pacote split APK)

Consulte as notas de cada lançamento para ver as atualizações
específicas da versão do jogo.

## Conteúdo do repositório

Este repositório contém os arquivos de patch para importação de
salvamentos e a documentação. As versões prontas para instalação são
publicadas separadamente em
[Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases).

## Aviso

Este é um projeto comunitário não oficial, sem vínculo ou aprovação do
desenvolvedor de Going Deeper. Going Deeper e seu conteúdo original
pertencem aos respectivos titulares dos direitos.
