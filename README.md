# GM Toolbox

**Ferramentas da GM Studio para configurar, manter e preparar PCs com Windows.**  
Windows 10 e 11 x64 · Português do Brasil · Uso pessoal e profissional gratuito · Sem cadastro

**[Baixar o GM Toolbox para Windows x64](https://github.com/gleibsonms/gm-toolbox/releases/latest/download/GM-Toolbox-PT-BR.exe)**  ·   [Versão mais recente e SHA-256](https://github.com/gleibsonms/gm-toolbox/releases/latest)  ·   [Central de Aplicativos](https://aplicativos.gextto.com.br/)

[![Arte ilustrativa do GM Toolbox com a visão geral do computador e as ferramentas do Windows](imagens/gm-toolbox.png)](https://github.com/gleibsonms/gm-toolbox/releases/latest/download/GM-Toolbox-PT-BR.exe)

## Primeiros passos

1. Baixe o instalador **GM-Toolbox-PT-BR.exe** pelo link acima. Ele já inclui o ambiente .NET 8 para x64.
2. Execute o instalador e aprove a solicitação de administrador do Windows. Abra **Visão geral** para conferir o hardware e o consumo de recursos.
3. Use **Ctrl + K** para localizar uma ferramenta pelo nome. Antes de fazer várias alterações, abra **Backup e restauração** e crie um ponto de restauração, se disponível.

> **Para quem já usa a versão 0.15.8 ou anterior**  
> Instale a versão mais recente pelo botão de download desta página uma vez. A partir da 0.15.9, o GM Toolbox consulta o novo endereço automaticamente ao abrir. Você também pode procurar atualizações em **Preferências → Configurações**.

## O que você pode fazer

| Área | Recursos |
| --- | --- |
| Visão geral e favoritos | Consulte a ficha do computador, acompanhe o uso de recursos, renomeie o PC e acesse seus favoritos. |
| Ajustes do Windows | Explore 206 ajustes de Windows, jogos, GPU, energia, rede, privacidade, personalização e limpeza do Brave. Confira a descrição de cada ajuste antes de aplicá-lo. |
| Processos e inicialização | Identifique processos por nome, ícone ou PID, acompanhe CPU, memória, disco e rede e gerencie os programas que abrem com o sistema. |
| Ferramentas do sistema | Acesse atalhos do Windows, personalize o menu de contexto, limpe arquivos temporários e escolha um plano de energia compatível com o PC. |
| Diagnóstico e reparos | Verifique arquivos do sistema com SFC e DISM e acesse opções de reparo para Windows Update, rede, áudio e impressão. |
| Aplicativos | Instale, atualize ou desinstale programas individualmente ou em lote. Gerencie aplicativos pré-instalados do Windows, consulte atualizações pelo WinGet e instale componentes do DirectX e do Visual C++. |
| Microsoft Office | Selecione os componentes do Office LTSC Professional Plus 2024, altere a instalação, confira a licença e veja as opções de migração do Office 2016. |
| Drivers | Localize dispositivos sem driver, compare versões, instale os pacotes escolhidos e faça uma nova verificação. A busca usa SDIO e o Catálogo da Microsoft. No modo somente HTTPS, usa apenas a Microsoft. |
| Windows e idioma | Consulte ou solicite a ativação oficial do Windows, abra o Windows Update e configure o português do Brasil, o teclado ABNT2, a região, os formatos e o fuso de Brasília. |
| Histórico e recuperação | Consulte as operações realizadas, desfaça os ajustes compatíveis e restaure as entradas de Registro incluídas no backup. Guarde seus arquivos pessoais em uma cópia separada. |
| Preferências | Veja o total de ajustes ativos, configure a rolagem suave e o modo silencioso para instaladores compatíveis e verifique atualizações do GM Toolbox. |

O GM Toolbox é gratuito. O Windows e o Office exigem licenças próprias. Alguns recursos dependem da edição do Windows, do hardware, do WinGet ou de acesso à internet. O Windows Single Language restringe a troca do idioma de exibição.

## Imagens ISO e pendrives de instalação

![Arte ilustrativa do GM Toolbox para download de ISOs e criação de pendrive bootável](imagens/isos-e-pendrive.png)

**Windows oficial**  
Baixe a ISO do Windows 11 em português do Brasil diretamente da Microsoft. Escolha **x64** ou **Arm64** de acordo com o computador de destino. A imagem é salva na pasta Downloads.

**Ghost Spectre e Atom OS**  
Consulte as edições disponíveis nos catálogos assinados. Confira versão, edição, arquitetura e tamanho antes de baixar. O GM Toolbox reúne as partes e verifica o SHA-256 de cada uma e da imagem final. São modificações de terceiros que podem alterar recursos e proteções do Windows. Para obter a imagem original, escolha **Windows oficial**.

**Pendrive bootável**  
Selecione uma ISO local, confira o dispositivo de destino e escolha GPT ou MBR para a primeira preparação com Ventoy. Depois, você pode adicionar outras imagens a um pendrive Ventoy compatível.

> **A primeira preparação apaga os dados do pendrive.** Faça uma cópia dos arquivos e confirme a letra, o nome e a capacidade do dispositivo antes de continuar.

## Distribuição e atualizações

O [link permanente do instalador](https://github.com/gleibsonms/gm-toolbox/releases/latest/download/GM-Toolbox-PT-BR.exe) acompanha a versão estável mais recente. O atualizador confere a assinatura da publicação, o tamanho e o SHA-256 do instalador antes de iniciá-lo. Para verificar o arquivo manualmente, compare o resultado de `Get-FileHash .\GM-Toolbox-PT-BR.exe -Algorithm SHA256` no PowerShell com o valor publicado na [release correspondente](https://github.com/gleibsonms/gm-toolbox/releases).

Este é o canal de distribuição do GM Toolbox. Os termos de uso gratuito e os avisos dos componentes de terceiros acompanham o aplicativo.

**GM Studio** · [Central de Aplicativos](https://aplicativos.gextto.com.br/)
