# Guia Completo: Instalando o xTool (Instalação Nativa) no Fedora

## 1. Objetivo

Este guia descreve o processo completo para instalar e configurar o ambiente de desenvolvimento **xTool** de forma **nativa** em um sistema Fedora Linux (ou similar). O método aqui apresentado inclui correções e soluções para problemas cruciais de dependências, permissões e uso de memória que não são abordados na documentação oficial.

## 2. O que é o xTool?

O xTool é uma ferramenta de linha de comando (CLI) não oficial projetada para atuar como uma ponte, permitindo que desenvolvedores possam compilar, testar e depurar aplicativos para iOS diretamente em ambientes de desenvolvimento Linux. Essencialmente, ele recria partes do fluxo de trabalho de desenvolvimento do Xcode para plataformas que não são da Apple, comunicando-se com o SDK oficial do Xcode e com dispositivos físicos conectados via USB.

## 3. Requisitos

* **Hardware:**
    * RAM: 16 GB no mínimo (32 GB recomendado).
    * Espaço em Disco: 60 GB de espaço livre.
    * Um iPhone ou iPad físico e um cabo USB de boa qualidade.
* **Software/Contas:**
    * Um Apple ID de desenvolvedor.
    * O arquivo `.xip` do Xcode baixado da página oficial: [developer.apple.com/download/all/](https://developer.apple.com/download/all/).

---

## Passo a Passo da Instalação Nativa

### Etapa A: Preparando o Ambiente e as Dependências

**1. Instale as Ferramentas Essenciais via Terminal:**
Instale o `git` para baixar o projeto e as utilidades `usbmuxd` e `libimobiledevice` para a comunicação com dispositivos Apple.
```bash
sudo dnf install git usbmuxd libimobiledevice-utils
```

**2. Instale a Linguagem Swift (Passo CRÍTICO):**
O xTool é escrito em Swift e depende de uma instalação funcional no seu sistema.
* Siga as instruções oficiais de instalação para a sua distribuição no site do Swift: **[https://www.swift.org/install/linux](https://www.swift.org/install/linux)**
* Após a instalação, verifique se o comando está acessível. Abra um **novo terminal** e digite:
    ```bash
    swift --version
    ```
* Se o comando não for encontrado, você precisará adicionar o diretório de instalação do Swift ao `PATH` do seu sistema (editando seu arquivo `~/.bashrc` ou `~/.zshrc`).

**3. Verifique a Conexão com o Dispositivo iOS:**
Este passo confirma que sua máquina consegue se comunicar com seu iPhone/iPad.
* Conecte seu dispositivo ao computador via USB.
* Desbloqueie o aparelho e toque em "Confiar" na mensagem que aparecerá na tela.
* No terminal, execute o comando:
    ```bash
    ideviceinfo
    ```
* Se informações como `DeviceName` e `SerialNumber` aparecerem, a conexão USB está funcionando perfeitamente.

---

### Etapa B: Instalação e Configuração do xTool

**1. Clone o Repositório do xTool:**
Este comando baixa o código-fonte da ferramenta para a sua máquina.
```bash
git clone [https://github.com/xtool-org/xtool.git](https://github.com/xtool-org/xtool.git)
cd xtool
```

**2. O Passo Mais Importante: A Extração do Xcode (`xtool setup`)**
Esta é a etapa onde a maioria dos erros de "falta de espaço" acontece, pois o processo tenta usar a memória RAM como disco temporário. Vamos forçá-lo a usar o seu disco rígido, que tem mais espaço.

* **Primeiro, crie uma pasta temporária no seu disco:**
    ```bash
    mkdir ~/temp_xcode_extraction
    ```
* **Em seguida, execute o `xtool setup` usando a variável `TMPDIR`:**
    ```bash
    TMPDIR=~/temp_xcode_extraction ./xtool setup
    ```
    * **Nota:** Se o comando `xtool setup` exigir privilégios de administrador por algum motivo, use a flag `-E` para preservar a variável: `sudo -E TMPDIR=~/temp_xcode_extraction ./xtool setup`

* Siga as instruções na tela. O `xTool` pedirá seu **Apple ID** e, em seguida, o **caminho completo** para o arquivo `.xip` do Xcode que você baixou.

**3. Limpeza (Opcional):**
Após a instalação ser concluída com sucesso, você pode remover a pasta temporária para economizar espaço.
```bash
rm -rf ~/temp_xcode_extraction
```

---

### Etapa C: Utilização Diária

Com o xTool instalado, o uso no dia a dia é simples.

1.  Abra um terminal e navegue até a pasta onde você clonou o projeto:
    ```bash
    cd ~/xtool
    ```
2.  Execute os comandos do xTool diretamente:
    * `./xtool list-devices` - Para ver os aparelhos conectados.
    * `./xtool install` - Para instalar o arquivo IPA no dispositivo apple conectado
    * `./xtool run` - Para compilar e executar seu projeto Xcode no dispositivo.
    * `./xtool launch` - Para rodar o aplicativo compilado no dispositivo conectado (Necesśario instalar o arquivo IPA primeiro)
    * `./xtool test`
    * `./xtool --help` - Para ver todas as opções.

---

### Apêndice: Solução de Problemas Comuns

* **Problema:** A extração do Xcode falha ou o `xtool` trava, mesmo com o truque do `TMPDIR`.
* **Causa Provável:** O seu arquivo `.xip` do Xcode foi corrompido durante o download.
* **Diagnóstico:** Tente descompactá-lo manualmente com `unzip Xcode_16.3.xip`. Se você receber um erro como `End-of-central-directory signature not found`, o arquivo está definitivamente corrompido.
* **Solução:** Baixe o arquivo `.xip` novamente, de preferência usando um método mais robusto como o `wget`:
    ```bash
    # Obtenha o link direto do site da Apple (inicie o download no navegador e copie o link da aba de downloads)
    wget -c "URL_LONGA_E_AUTENTICADA_AQUI"
    ```
