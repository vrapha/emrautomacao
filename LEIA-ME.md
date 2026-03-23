# EMR Extrator — Office Add-in para Excel Online

Converte arquivos `.pptx` de questões diretamente para a planilha do Excel Online (OneDrive).

---

## O que está nesta pasta

| Arquivo | O que é |
|---|---|
| `taskpane.html` | O painel lateral do add-in (toda a interface + lógica de extração) |
| `manifest.xml` | O "cadastro" do add-in no Excel — aponta para onde o HTML está hospedado |

---

## PASSO A PASSO COMPLETO

### Etapa 1 — Criar conta no GitHub (se não tiver)

1. Acesse **github.com** e clique em **Sign up**
2. Crie uma conta gratuita com qualquer e-mail

---

### Etapa 2 — Criar o repositório

1. Após logar, clique no **+** no canto superior direito → **New repository**
2. Em **Repository name** coloque: `emr-addin`
3. Marque a opção **Public** (obrigatório para o GitHub Pages funcionar)
4. Clique em **Create repository**

---

### Etapa 3 — Fazer upload dos arquivos

1. Dentro do repositório recém criado, clique em **Add file → Upload files**
2. Arraste os dois arquivos desta pasta:
   - `taskpane.html`
   - `manifest.xml`
3. Clique em **Commit changes**

---

### Etapa 4 — Ativar o GitHub Pages

1. No repositório, clique em **Settings** (engrenagem)
2. No menu lateral esquerdo, clique em **Pages**
3. Em **Source**, selecione **Deploy from a branch**
4. Em **Branch**, selecione **main** e a pasta **/ (root)**
5. Clique em **Save**
6. Aguarde 1-2 minutos. Sua URL será:
   ```
   https://SEU-USUARIO.github.io/emr-addin/
   ```

---

### Etapa 5 — Atualizar o manifest.xml com sua URL

1. No GitHub, abra o arquivo `manifest.xml`
2. Clique no ícone de lápis (editar)
3. Substitua **todas** as ocorrências de `SEU-USUARIO` pelo seu nome de usuário real do GitHub
   - Exemplo: se seu usuário é `joaosilva`, troque `SEU-USUARIO` por `joaosilva`
   - São 6 ocorrências no arquivo
4. Clique em **Commit changes**

---

### Etapa 6 — Baixar o manifest.xml atualizado

1. No GitHub, abra o arquivo `manifest.xml`
2. Clique em **Raw**
3. Clique com botão direito na página → **Salvar como...**
4. Salve o arquivo como `manifest.xml` no seu computador

---

### Etapa 7 — Carregar o add-in no Excel Online

1. Acesse **excel.microsoft.com** e abra ou crie uma planilha no OneDrive
2. Clique na aba **Inserir** no menu superior
3. Clique em **Suplementos do Office** (ou "Add-ins")
4. Na janela que abrir, clique em **Carregar Suplemento** ou **Upload My Add-in**
5. Clique em **Procurar** e selecione o `manifest.xml` que você baixou
6. Clique em **Carregar** (ou Upload)
7. O painel lateral do EMR Extrator abrirá automaticamente na direita ✅

---

### Etapa 8 — Usar

A partir de agora, sempre que quiser usar:

1. No Excel Online, vá em **Inserir → Suplementos do Office → Meus Suplementos**
2. Clique em **EMR Extrator**
3. O painel abre na lateral direita
4. Selecione a área, atribua professores, escolha o `.pptx` e clique em **Iniciar Extração**
5. As questões aparecem na aba **Questões** da planilha automaticamente

---

## Dúvidas frequentes

**O add-in sumiu após fechar o Excel?**
Vá em Inserir → Suplementos do Office → Meus Suplementos e clique nele novamente.

**Apareceu erro "Não é possível carregar"?**
Verifique se substituiu corretamente `SEU-USUARIO` no manifest.xml e se o GitHub Pages está ativo.

**Preciso de permissão de admin da empresa?**
Não! O sideloading (carregar manualmente via manifest.xml) funciona sem admin.
Se quiser distribuir para toda a equipe sem que cada um precise fazer upload, aí precisaria de admin para publicar no catálogo da organização.
