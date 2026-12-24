# CAPRI — Utilitário de Manutenção, Backup e Diagnóstico para Windows

![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%20%7C%2011%20(x64)-0078D6?style=flat-square&logo=windows)
![Linguagem](https://img.shields.io/badge/C%23-.NET%20Framework%204.8-512BD4?style=flat-square&logo=dotnet)
![UI](https://img.shields.io/badge/Interface-WPF-60CDFF?style=flat-square)
![Dependências](https://img.shields.io/badge/Depend%C3%AAncias-Zero%20Externas-2ECC71?style=flat-square)
![Release](https://img.shields.io/github/v/release/Rfael-Watt/capri-releases?style=flat-square&label=Vers%C3%A3o&color=0078D6)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-lightgrey?style=flat-square)

O **CAPRI** é uma ferramenta desktop portátil desenvolvida em **C# (.NET Framework 4.8 / WPF)** para automatizar rotinas de suporte técnico e bancada — reunindo pós-formatação, backup seletivo, otimização de desempenho, diagnóstico de hardware e emissão de laudos em um **único executável sem dependências externas**.

O projeto nasceu de uma necessidade prática no dia a dia de manutenção de computadores: reduzir tarefas manuais repetitivas, evitar erros em backups de clientes e padronizar diagnósticos de forma rápida e confiável, inclusive em notebooks antigos ou com HDD mecânico.

---

## Funcionalidades Principais

### 1. Pós-Formatação e Padronização
- Instalação automatizada e silenciosa de aplicativos essenciais (com suporte a instaladores locais, download direto e fallback via `winget`).
- Sincronização de fuso horário (Brasília) e NTP, ajustes de energia, NumLock, efeitos visuais personalizados e organização da barra de tarefas.
- Desativação automática e reversível de aplicativos pesados na inicialização (Java Update, navegadores em 2º plano, OneDrive e AnyDesk).
- Execução fracionada dos ajustes entre os instaladores para evitar sobrecarga de disco e CPU.

### 2. Backup e Restauração Seletiva
- Cópia seletiva de pastas do usuário (incluindo OneDrive), perfis de navegadores (Chrome, Edge e Firefox sem cache inútil) e Notas Autoadesivas.
- Preservação de pastas extras fora do padrão na raiz `C:\` (como sistemas fiscais e ERPs locais) dentro da pasta `RAIZ`.
- Exportação e restauração de perfis Wi-Fi (com relatório legível), inventário e filas de impressoras (`PrintBrm`), credenciais e drivers (`DISM` / `PnPUtil`).
- Geração automática de `resumo_backup.txt` com estatísticas do Robocopy, alertas de arquivos falhos e inventário dos programas instalados na máquina de origem.

### 3. Otimização e Análise de Lentidão
- Limpeza paralela de arquivos temporários, caches de navegadores, Windows Update, DirectX, dumps (WER), fila de impressão e cache DNS.
- Desativação de telemetria pesada, Delivery Optimization P2P, execução em segundo plano de navegadores e Xbox Game Bar/DVR.
- Monitor ao vivo de consumo de CPU, RAM e Disco + **Analisador de Lentidão** completo com gerenciamento reversível da aba *Inicializar* (`StartupApproved`).
- Reparos rápidos de 1 clique (destravar Spooler de impressão e reconstruir cache de ícones/miniaturas) e rotinas opcionais de ponto de restauração, `DISM + SFC` e verificação rápida do Defender.

### 4. Diagnóstico, Raio-X e Testes de Bancada
- Leitura completa de hardware via WMI e tabelas **SMBIOS** (modelo, placa-mãe, CPU, slots e módulos de RAM, GPU, armazenamento, BitLocker, bateria e drivers).
- Monitoramento de temperatura da CPU em tempo real com cadeia de fallbacks sem DLLs externas (`MSAcpi_ThermalZoneTemperature` → `ThermalZoneInformation` → namespaces WMI locais de `LibreHardwareMonitor`/`OpenHardwareMonitor` → `Win32_TemperatureProbe`).
- Análise de histórico de telas azuis (BSOD nos últimos 60 dias) e **Raio-X do disco `C:`** para localizar pastas que mais ocupam espaço.
- Exportação de laudo técnico formatado em **TXT** e **HTML** + registro local persistente das intervenções (`Win+R` → `relatoriocapri`).
- Suíte integrada de testes rápidos de bancada: teclado, tela, áudio, microfone, mouse, webcam, estresse de CPU, disco e memória RAM.

---

## Destaques Técnicos e Arquitetura

- **Zero dependências externas:** compilado diretamente com `csc.exe` do .NET Framework 4.8 usando apenas bibliotecas nativas do Windows, WMI e P/Invoke Win32.
- **Execução assíncrona resiliente:** rotinas pesadas isoladas em `Task.Run` com suporte completo a `CancellationToken` (interrupção limpa de processos filhos via `Ctrl+B`).
- **Timeout de segurança em processos auxiliares:** comandos de sistema (`powercfg`, `schtasks`, `sc`, `w32tm`, `netsh`, `winget`, `defrag`, etc.) contam com limite de tempo e encerramento da árvore de processos (`KillProcessTree`) para impedir travamentos em máquinas com serviços corrompidos.
- **I/O adaptativo (SSD vs. HDD):** detecção do tipo de mídia do disco do sistema (`MSFT_PhysicalDisk` + fallback `Win32_DiskDrive`) usada tanto para calibrar o paralelismo (`/MT`) do Robocopy quanto para ajustar a fluidez da interface (**60 FPS em SSD** e **30 FPS em HDD**).
- **Otimização de interface WPF:** cache de pincéis congelados (`Frozen Brushes`), suporte a Mica no Windows 11 via DWM (`DwmSetWindowAttribute`) e pausa automática de timers/animações durante tarefas ativas ou janela minimizada.
- **Auto-update integrado:** verificação de novas versões via API pública do GitHub Releases com comparação semântica de versão e substituição segura do executável.

---

## Estrutura do Projeto

```text
CAPRI_CS/
├── MainWindow.xaml             # Interface WPF (layout dark e componentes visuais)
├── Program.cs                  # Ciclo de vida da janela, estado da UI e animações adaptativas
├── InstallModule.cs            # Automação pós-formatação, ajustes do sistema e barra de tarefas
├── BackupModule.cs             # Backup/restauração via Robocopy, Wi-Fi, impressoras e resumo
├── OptimizationModule.cs       # Limpeza paralela, efeitos visuais, inicialização e debloat
├── SlowdownAnalyzerModule.cs   # Monitor ao vivo (CPU/RAM/Disco) e controle de inicialização
├── DiagnosticModule.cs         # WMI/SMBIOS, sensores térmicos, BSOD e laudos TXT/HTML
├── DiskXrayModule.cs           # Mapeamento de uso de espaço no disco C:
├── HardwareTestsModule.cs      # Testes interativos de periféricos e hardware em bancada
├── AutoUpdateModule.cs         # Verificação e download de releases no GitHub
├── ProcessAndWebHelper.cs      # Gerenciamento de processos, timeouts, downloads e Robocopy
├── MachineReportLogger.cs      # Histórico local das manutenções executadas na máquina
├── NativeMethods.cs            # Interoperabilidade Win32 (P/Invoke)
├── AssemblyInfo.cs             # Metadados e versionamento do executável
├── app.manifest                # Elevação UAC, DPI PerMonitorV2 e suporte a caminhos longos
└── Compilar_CAPRI.bat          # Build automatizado via csc.exe (sem depender do Visual Studio)
```

---

## Requisitos e Como Compilar

### Requisitos para execução
- Windows 10 ou Windows 11 (64 bits)
- .NET Framework 4.8 (já incluso nativamente no Windows 10/11)
- Execução como Administrador (necessária para rotinas de sistema, backup de drivers/serviços e diagnóstico WMI)

### Download da versão compilada
Baixe o executável pronto (`CAPRI.exe`) na aba **[Releases](https://github.com/Rfael-Watt/capri-releases/releases)**.

### Compilando a partir do código-fonte
Não é necessário instalar o Visual Studio ou SDKs externos — o próprio compilador nativo do .NET Framework 4.8 no Windows compila o projeto:

```bat
git clone [https://github.com/Rfael-Watt/capri-releases.git](https://github.com/Rfael-Watt/capri-releases.git)
cd capri-releases/CAPRI_CS
Compilar_CAPRI.bat
```

O script gera o `CAPRI.exe` otimizado na pasta, exibe o hash **SHA-256** e registra os atalhos `capri` e `relatoriocapri` no diálogo Executar (`Win+R`).

---

## Licença

Distribuído sob a licença **MIT**. Consulte o arquivo `LICENSE` para mais detalhes.

---

## Autor

Desenvolvido por **Rafael Henrique** — Técnico em Informática & estudante de Ciências da Computação.
Linkedin:https://www.linkedin.com/in/rafael-henrique-962143336?utm_source=share_via&utm_content=profile&utm_medium=member_android
[![GitHub](https://img.shields.io/badge/GitHub-Rfael--Watt-181717?style=flat-square&logo=github)](https://github.com/Rfael-Watt)
