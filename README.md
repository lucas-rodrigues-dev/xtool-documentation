# xTool no Fedora Linux: instalação, configuração e troubleshooting

Este guia reúne o processo de instalação e configuração do xTool no Fedora Linux, além de soluções para problemas encontrados durante meus testes com a ferramenta, principalmente na preparação do ambiente, na comunicação com dispositivos iOS e na extração do Xcode.

A ideia é facilitar a utilização do xTool por quem deseja explorar o desenvolvimento iOS no Linux, sem precisar utilizar uma máquina virtual com macOS.

> **Nota:** Esta é uma documentação independente, baseada em experiências práticas e complementada por referências oficiais. O xTool foi desenvolvido e é mantido pela comunidade do projeto [xtool-org/xtool](https://github.com/xtool-org/xtool). Não sou autor da ferramenta.

## 1. O que é o xTool?

O xTool é uma ferramenta open source de linha de comando que permite compilar, assinar e instalar aplicações iOS em ambientes como Linux, Windows (via WSL) e macOS. No Linux, seu fluxo de desenvolvimento utiliza o Swift Package Manager (SwiftPM) e um SDK preparado a partir do Xcode.

Ele não substitui todos os recursos do Xcode. A compatibilidade com projetos, frameworks e funcionalidades específicas depende da versão utilizada.

## 2. Requisitos

- Fedora Linux instalado nativamente.
- 16 GB de RAM como recomendação inicial (32 GB oferecem maior margem durante a extração do SDK).
- Pelo menos 60 GB de espaço livre como referência inicial; a necessidade real varia conforme a versão do Xcode.
- Swift em versão compatível com a release do xTool.
- iPhone ou iPad físico e cabo USB com suporte à transferência de dados, para testar no dispositivo.
- Conta Apple e arquivo Xcode `.xip` obtido no portal oficial da Apple.

Os valores de memória e armazenamento são referências práticas, não requisitos mínimos oficiais. Consulte a [documentação de instalação](https://xtool.sh/documentation/xtool/installation-linux/) para verificar a combinação compatível de Swift, Xcode e xTool.

### Ambiente de testes

O ambiente utilizado como base para este guia foi o Fedora Linux. As versões exatas do ambiente original ainda não estão registradas nesta documentação. Para identificar seu próprio ambiente e facilitar a reprodução de problemas, execute:

```bash
cat /etc/os-release
uname -m
swift --version
free -h
df -h
```

As instruções atualizadas conforme o projeto oficial não foram integralmente retestadas no ambiente original.

## 3. Preparação do ambiente

### 3.1. Dependências

Instale as ferramentas necessárias para o download da CLI e a comunicação com dispositivos Apple:

```bash
sudo dnf install git curl usbmuxd libimobiledevice-utils
```

### 3.2. Swift

Siga as instruções de instalação para sua distribuição em [swift.org/install/linux](https://www.swift.org/install/linux).

Abra um novo terminal e confirme se o Swift está disponível:

```bash
swift --version
command -v swift
```

Se o comando não for encontrado, confira a instalação e a configuração da variável `PATH` no arquivo de configuração do seu shell, como `~/.bashrc` ou `~/.zshrc`.

### 3.3. Comunicação com o iPhone ou iPad

Conecte o dispositivo via USB, desbloqueie a tela e autorize a conexão ao computador quando solicitado.

```bash
ideviceinfo
```

Se o comando retornar as informações do aparelho, a comunicação básica com o dispositivo está funcionando.

## 4. Instalação nativa do xTool

O fluxo de instalação atualmente documentado pelo projeto utiliza um AppImage. Não é necessário utilizar Docker ou uma máquina virtual, nem clonar o código-fonte apenas para executar a ferramenta.

Confira a arquitetura do sistema:

```bash
uname -m
```

Acesse as [releases oficiais do xTool](https://github.com/xtool-org/xtool/releases) e selecione o AppImage correspondente à arquitetura e à versão desejada. Para instalar a release mais recente no diretório de executáveis do seu usuário:

```bash
mkdir -p "$HOME/.local/bin"

curl -fL "https://github.com/xtool-org/xtool/releases/latest/download/xtool-$(uname -m).AppImage" \
  -o "$HOME/.local/bin/xtool"

chmod +x "$HOME/.local/bin/xtool"
```

Verifique a instalação:

```bash
xtool --help
```

Caso o terminal não encontre o comando, adicione o diretório ao `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Para tornar a alteração permanente, adicione essa linha ao arquivo de configuração do seu shell.

Se preferir consultar o código-fonte, ele pode ser obtido pelo repositório oficial:

```bash
git clone https://github.com/xtool-org/xtool.git
```

Clonar o repositório não instala a CLI automaticamente.

## 5. Configuração do SDK e autenticação

Baixe a versão compatível do Xcode pelo [Apple Developer Downloads](https://developer.apple.com/download/all/). O arquivo `.xip` será utilizado pelo xTool na preparação do SDK.

### 5.1. Evitando problemas de armazenamento temporário

Durante meus testes no Fedora, encontrei problemas de espaço durante a extração do Xcode. Dependendo da configuração do Linux, o diretório `/tmp` pode estar montado em um sistema de arquivos temporário em memória (tmpfs), cuja capacidade é limitada.

Antes de iniciar o setup, verifique o armazenamento:

```bash
findmnt -T /tmp
findmnt -T "$HOME"
df -h /tmp "$HOME"
free -h
```

Se o diretório pessoal estiver em um sistema de arquivos com espaço suficiente, crie uma pasta temporária nele e direcione a extração para essa pasta:

```bash
mkdir -p "$HOME/temp_xcode_extraction"
chmod 700 "$HOME/temp_xcode_extraction"

TMPDIR="$HOME/temp_xcode_extraction" xtool setup
```

Se você estiver utilizando um executável local, substitua `xtool setup` por `./xtool setup`.

O uso de `TMPDIR` foi a alternativa encontrada durante os testes para contornar limitações do armazenamento temporário. Ele não garante a resolução de todos os erros de extração, especialmente em versões diferentes da ferramenta.

### 5.2. Autenticação e extração

Siga as instruções exibidas pela CLI. Dependendo da versão do xTool, a autenticação pode ocorrer por chave da API do App Store Connect (para membros do Apple Developer Program) ou por conta Apple e autenticação de dois fatores, utilizando APIs privadas.

Informe o caminho do arquivo `.xip` baixado anteriormente e aguarde a conclusão do processamento.

Evite executar o setup como root, pois o SDK e as configurações devem ficar associados ao seu usuário. Nunca publique credenciais, chaves de API ou links autenticados em issues ou commits.

### 5.3. Validação

Após o setup, confira o SDK e os dispositivos disponíveis:

```bash
swift sdk list
xtool devices
```

O SDK Darwin deve aparecer na listagem. Se o dispositivo conectado for reconhecido, prossiga para o fluxo de desenvolvimento.

Depois de validar a instalação, a pasta temporária criada para a extração pode ser removida, desde que não contenha arquivos necessários.

## 6. Utilização diária

Os comandos abaixo correspondem à interface documentada pelo projeto oficial. Consulte o help da versão que você instalou, pois os subcomandos podem mudar entre releases.

| Comando | Finalidade |
| --- | --- |
| `xtool --help` | Consultar os comandos disponíveis |
| `xtool devices` | Listar dispositivos conectados |
| `xtool new` | Criar um projeto SwiftPM para o xTool |
| `xtool dev` | Compilar e executar um projeto compatível |
| `xtool install` | Instalar um arquivo IPA no dispositivo |
| `xtool launch` | Iniciar um aplicativo instalado |
| `xtool uninstall` | Remover um aplicativo instalado |

Para consultar os argumentos de um comando:

```bash
xtool help install
xtool help dev
```

Em versões que exigem o Modo Desenvolvedor no iOS, siga as [instruções da Apple](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).

Para criar e executar uma primeira aplicação, consulte o [tutorial oficial](https://xtool.sh/documentation/xtool/).

## 7. Troubleshooting

### Dispositivo iOS não reconhecido

Confira se o dispositivo está desbloqueado, se a conexão foi autorizada e se o cabo suporta transferência de dados.

```bash
idevice_id -l
idevicepair validate
systemctl status usbmuxd
```

Se necessário, desconecte e reconecte o dispositivo. Caso haja falha no serviço, consulte os logs:

```bash
journalctl -u usbmuxd -n 50 --no-pager
```

### Falha na extração do Xcode

Verifique o espaço disponível, a memória, o local usado para arquivos temporários e a compatibilidade das versões:

```bash
df -h /tmp "$HOME"
free -h
ls -lh ~/Downloads/*.xip
```

Se o download estiver incompleto ou houver falha na leitura do arquivo, obtenha uma nova cópia pelo portal oficial da Apple. Um arquivo XIP não é um ZIP convencional; portanto, uma falha no comando `unzip` não comprova corrupção.

### AppImage não executa

Confira as permissões do binário. Se o erro mencionar FUSE ou `libfuse.so.2`, verifique os pacotes disponíveis na sua versão do Fedora:

```bash
sudo dnf install fuse fuse-libs
```

Consulte também o [guia de troubleshooting do AppImage](https://github.com/AppImage/AppImageKit/wiki/FUSE).

### SDK ausente ou erro de compilação

Confira se a preparação do SDK terminou corretamente e se as versões do Swift, xTool e Xcode são compatíveis:

```bash
swift --version
swift sdk list
xtool --help
```

Caso o problema persista, consulte as [issues do xTool](https://github.com/xtool-org/xtool/issues) antes de reinstalar ou remover arquivos do SDK.

## 8. Outras distribuições Linux

O foco deste guia é o Fedora. Parte do procedimento pode ser adaptada para outras distribuições, principalmente a instalação das dependências.

| Distribuição | Exemplo de instalação das dependências |
| --- | --- |
| Fedora | `sudo dnf install git curl usbmuxd libimobiledevice-utils` |
| Debian, Ubuntu e Linux Mint | `sudo apt install git curl usbmuxd libimobiledevice-utils` |

A disponibilidade de pacotes, bibliotecas, versões do Swift e permissões USB pode variar. Essas adaptações são referências, não uma confirmação de que o procedimento completo foi testado em cada distribuição.

## 9. Contribuições

Encontrou algum erro, conseguiu reproduzir o procedimento em outra distribuição ou identificou uma solução diferente? Fique à vontade para abrir uma issue ou enviar um pull request neste repositório.

Ao relatar um problema, inclua a distribuição, a versão do xTool, a versão do Swift e do Xcode e a mensagem de erro, removendo qualquer dado pessoal ou credencial.

## 10. Referências e créditos

- [xTool — repositório oficial](https://github.com/xtool-org/xtool)
- [xTool — documentação oficial](https://xtool.sh/documentation/xtool/)
- [xTool — releases](https://github.com/xtool-org/xtool/releases)
- [Swift — instalação no Linux](https://www.swift.org/install/linux)
- [Apple Developer Downloads](https://developer.apple.com/download/all/)
- [libimobiledevice](https://libimobiledevice.org/)
- [Fedora Packages](https://packages.fedoraproject.org/)

**Autor deste guia:** [Lucas Rodrigues Mendes](https://github.com/lucas-rodrigues-dev).

Os créditos pelo desenvolvimento do xTool pertencem aos mantenedores e contribuidores do projeto original.
