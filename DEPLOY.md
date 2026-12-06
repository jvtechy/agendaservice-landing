# Deploy — GitHub + Vercel (projeto #2)

O **app** continua em: https://agendaservice.vercel.app  
A **landing** será um **segundo projeto** na Vercel.

---

## Passo 1 — Criar repositório no GitHub

1. Abra: https://github.com/new  
2. **Owner:** `jvtechy`  
3. **Repository name:** `agendaservice-landing`  
4. Deixe **vazio** (sem README, sem .gitignore)  
5. Clique **Create repository**

---

## Passo 2 — Enviar código (PowerShell)

```powershell
cd c:\JVTECHY\PROJETOS\AGENDASERVICE\agendaservice-landing

git init
git add .
git commit -m "Initial commit: landing page AgendaService"
git branch -M main
git remote add origin https://github.com/jvtechy/agendaservice-landing.git
git push -u origin main
```

*(Se o remote já existir, use apenas `git push -u origin main`.)*

---

## Passo 3 — Novo projeto na Vercel

1. https://vercel.com/new  
2. **Import** o repositório `jvtechy/agendaservice-landing`  
3. **Configure Project:**

| Campo | Valor |
|---|---|
| Project Name | `agendaservice-landing` |
| Framework Preset | **Other** |
| Root Directory | `./` |
| Build Command | *(vazio)* |
| Output Directory | *(vazio)* |
| Install Command | *(vazio)* |

4. **Deploy**

URL gerada (exemplo): `https://agendaservice-landing.vercel.app`

---

## Passo 4 — Testar

1. Abra a URL da landing  
2. Clique **Solicitar Serviço Agora** ou **Acessar Web App**  
3. Deve abrir: `https://agendaservice.vercel.app`

---

## Passo 5 — WhatsApp no formulário (opcional)

Edite `js/config.js`, commit e push:

```js
whatsappLeads: '5511999999999',
```

A Vercel redeploya automaticamente.

---

## Resumo

```
agendaservice-landing.vercel.app  →  landing (marketing)
agendaservice.vercel.app          →  app (já no ar, intacto)
```
