# 🚀 Como Baixar e Executar

Siga o passo a passo abaixo para rodar a auditoria no seu computador Windows.

---

## ⚙️ Pré-requisitos

* **Sistema Operacional:** Windows 10 ou Windows 11.
* **Python 3.x:** É necessário ter o Python instalado e adicionado ao `PATH` do Windows. 
  * *Não tem o Python?* Baixe gratuitamente em [python.org](https://www.python.org/downloads/) (na instalação, lembre-se de marcar a opção **"Add Python to PATH"**).

---

## 📥 Passo a Passo

1. Na página principal do repositório, clique no botão verde **`<> Code`** e selecione **`Download ZIP`**.
2. Localize o arquivo `.zip` baixado no seu computador, clique com o botão direito sobre ele e escolha **"Extrair Tudo..."** (Extract All).
   > ⚠️ **Importante:** Não execute os arquivos de dentro do ZIP sem extrair antes, pois o script não conseguirá localizar os arquivos necessários.
3. Abra a pasta extraída e dê um **duplo clique** no arquivo **`open.bat`**.
4. Aguarde alguns segundos enquanto o CMD coleta as informações da placa de vídeo (`dxdiag`) e do sistema (`systeminfo`).
5. Ao final do relatório, pressione **ENTER** para fechar a janela.