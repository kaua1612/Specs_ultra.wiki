# 🖥️ Documentação — Auditoria de Hardware / PC Audit

Bem-vindo à Wiki oficial do projeto! Esta ferramenta foi desenvolvida em **Python** e **Batch** para realizar um diagnóstico rápido e seguro das especificações de hardware e rede de computadores com sistema operacional **Windows**.

---

## 📋 O que o script verifica?

Ao executar o programa, ele gera um relatório completo diretamente no Prompt de Comando (CMD) contendo:

| Categoria | Informações Coletadas |
| :--- | :--- |
| **Sistema Operacional** | Sistema, versão, arquitetura (32/64 bits), nome do PC, usuário atual e diretório de execução. |
| **Processador (CPU)** | Modelo/identificação, quantidade de núcleos lógicos e detalhes físicos. |
| **Memória RAM** | Memória física total e disponível. |
| **Placa de Vídeo (GPU)** | Nome da placa, memória de vídeo total, dedicada e compartilhada (via `dxdiag`). |
| **Armazenamento** | Capacidade total, espaço usado e espaço livre da unidade `C:\`. |
| **Unidades Disponíveis** | Lista de todas as partições e discos conectados ao computador. |
| **Rede** | Nome do host e endereços IPv4 ativos. |
| **BIOS** | Versão e fabricante da BIOS. |
| **Data e Hora** | Registro exato do momento em que a auditoria foi realizada. |

---

## 🔒 Segurança e Privacidade

* **100% Código Aberto:** Todo o código pode ser inspecionado diretamente nos arquivos `.py` e `.bat` do repositório.
* **Sem Coleta de Dados:** Nenhuma informação é enviada para a internet ou servidores externos. Tudo é exibido apenas na tela do seu próprio computador.
* **Sem Privilégios de Administrador:** O script utiliza comandos nativos de leitura do Windows (`systeminfo`, `dxdiag`, `ipconfig`, `fsutil`), não exigindo permissão de administrador nem alterando configurações do sistema.