# 🛠️ Solução de Problemas (FAQ)

### 1. O CMD abre e fecha imediatamente sem mostrar nada
* **Causa:** O Python não está instalado no computador ou não foi adicionado às variáveis de ambiente (`PATH`).
* **Solução:** Reinstale o Python pelo site oficial e marque a caixa **"Add python.exe to PATH"** na primeira tela do instalador.

### 2. Aparece a mensagem "O sistema não pode encontrar o arquivo especificado"
* **Causa:** Você tentou abrir o `open.bat` diretamente de dentro do arquivo `.zip` compactado, ou separou o `open.bat` do arquivo `.py`.
* **Solução:** Extraia todos os arquivos do ZIP para uma mesma pasta e execute o `open.bat` a partir dela.

### 3. O programa demora alguns segundos na parte da Placa de Vídeo
* **Causa:** Comportamento normal. O script executa o utilitário nativo `dxdiag` em segundo plano para ler a memória dedicada e o nome exato da GPU, o que leva cerca de 5 a 15 segundos dependendo do computador.

### 4. O Windows Defender ou antivírus exibiu um aviso ao abrir o `.bat`
* **Causa:** Arquivos `.bat` baixados da internet costumam gerar um alerta preventivo do *Windows SmartScreen* por serem scripts de terminal.
* **Solução:** Clique em **"Mais informações"** e depois em **"Executar assim mesmo"**. Você pode abrir o `open.bat` com o Bloco de Notas antes para conferir que ele apenas inicia o script Python.