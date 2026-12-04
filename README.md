# BereiaShow

Software desktop para controlar a iluminação DMX de igrejas **ao vivo, por tela touch**, usando a interface Lumikit PRO 2 (Art-Net → DMX, 2 universos). Funciona 100% offline e foi feito para quem opera a luz durante o culto, sem precisar entender de canais DMX.

![Tela de operação do BereiaShow](assets/operacao.jpg)

## Baixar

### **[Abrir a página de download](https://bruno-fur.github.io/bereiashow-releases/)**

Ou direto aqui no GitHub: [Releases → Latest](../../releases/latest) → em **Assets**, baixe o arquivo do Windows
(`BereiaShow-Setup-<versão>.exe`) ou do Mac (`BereiaShow-macOS-<versão>.tar.gz`).

## Instalar

- Windows 10 ou 11 (64 bits). Não precisa instalar .NET.
- O instalador já instala o que faltar (WebView2), libera a porta Art-Net no firewall e registra o certificado
  do BereiaShow.
- Na primeira instalação o Windows pode avisar "Editor desconhecido" ou "O Windows protegeu o computador":
  clique em **Mais informações → Executar assim mesmo**. Nas atualizações seguintes aparece "BereiaShow".
- Para atualizar, baixe a versão nova e instale por cima: seus shows e configurações são mantidos.
- Para conectar na Lumikit: dentro do BereiaShow, menu **☰ → Conectar Lumikit**.

## Manual

**[Baixar o manual do usuário (PDF)](https://github.com/bruno-fur/bereiashow-releases/releases/latest/download/Manual-BereiaShow.pdf)**: o que cada tela faz, com imagens.

Dentro do BereiaShow também tem o passo a passo: menu **☰ → Ajuda**.

---

## O que ele faz

- **Operação por função, não por canal:** a pessoa escolhe "cor", "strobe" ou "dimmer", e o programa traduz para os canais de cada aparelho, mesmo quando os modelos são diferentes.
- **Cor inteligente:** converte a cor escolhida para RGB, RGBW, RGBWA, roda de cor ou só branco/âmbar, conforme o aparelho.
- **Ordem do culto e repertório:** cada momento do culto e cada parte de uma música (verso, refrão, ponte) tem a sua luz, com o botão **PRÓXIMO ▶**.
- **Efeitos sincronizados por software** (strobe, pulso, onda, chase, arco-íris) entre aparelhos diferentes, com BPM por toques ou pelo áudio do PC.
- **Editor de cenas às cegas** com prévia 3D do palco, para montar a luz sem mexer no palco.
- **Integrações:** Holyrics (a luz da música começa sozinha quando ela aparece no telão), interruptores Sonoff da nave e detecção de batida pelo áudio.

## Por dentro do projeto

Projeto pessoal desenvolvido por [Bruno Fidelis Furtado](https://www.linkedin.com/in/brunofur).

**Stack:** .NET 8 · C# · ASP.NET Core (minimal API) · SignalR · WPF + WebView2 · React · TypeScript · Vite · zustand · Three.js · xUnit · Inno Setup

**Arquitetura**

```
BereiaShow.Desktop  (WPF + WebView2)  ── janela do app e watchdog do servidor
        │  REST + SignalR
BereiaShow.Server   (ASP.NET Core)    ── API, hub em tempo real e interface React
        │
BereiaShow.Engine   (thread própria)  ── engine DMX a 40 Hz, efeitos, fades, Art-Net
        │  UDP 6454 (Art-Net)
Lumikit PRO 2  ──►  aparelhos DMX
```

**Decisões técnicas**

- **A luz nunca pode parar no meio do culto.** Janela e servidor rodam em processos separados: se a interface travar, a luz continua. O Desktop é o watchdog e reinicia o servidor em 1 a 2 s, restaurando o último estado.
- **Engine em tempo real:** thread dedicada a 40 Hz com `Stopwatch`, sem alocação de memória por quadro (buffers e pacotes reaproveitados) e GC em modo de baixa latência. Nenhuma exceção derruba o laço.
- **Protocolo Art-Net implementado do zero** (pacote ArtDmx do Art-Net 4), com mescla HTP para intensidade e LTP para o resto.
- **Estado ao vivo por SignalR**, só com as diferenças e no máximo 30 vezes por segundo, para a interface continuar leve em notebook simples.
- **Shows salvos com segurança:** gravação atômica, autosave, backups versionados, recuperação após fechamento inesperado e migração entre versões do formato.
- **Testes automatizados** do engine com xUnit e instalador próprio, que publica o programa self-contained (sem exigir .NET instalado).

> O código-fonte do BereiaShow é privado. Este repositório contém só os instaladores e a página de download. Os arquivos "Source code" que o GitHub mostra em cada versão trazem apenas esta página, não o programa.
