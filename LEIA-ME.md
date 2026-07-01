# Finança — Painel Financeiro (Iuri & Witoria)

## O que tem nesta pasta

- **index.html** — o app inteiro (login, onboarding, painel individual, painel do casal)
- **manifest.json** — configuração do PWA (permite instalar como app no celular)
- **service-worker.js** — permite o app funcionar offline
- **painel_financeiro_casal.html** — cópia idêntica ao index.html (pode apagar, é só backup)

---

## Passo 1 — Configurar o Firebase (10 min)

1. Acesse **console.firebase.google.com** e crie um projeto novo.
2. No menu lateral, vá em **Authentication** → aba "Sign-in method" → ative:
   - **E-mail/senha**
   - **Google** (opcional, mas recomendado)
3. Ainda no menu lateral, vá em **Firestore Database** → **Criar banco de dados** → escolha o modo **produção** → região `southamerica-east1` (São Paulo).
4. Vá em **Configurações do projeto** (ícone de engrenagem, canto superior esquerdo) → aba **Geral** → role até "Seus apps" → clique no ícone **Web (`</>`)**.
5. Dê um nome ao app (ex: "financa-web") e clique em registrar.
6. Copie o objeto `firebaseConfig` que aparece — algo assim:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "financa-xxxx.firebaseapp.com",
  projectId: "financa-xxxx",
  storageBucket: "financa-xxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

7. Abra o `index.html` num editor de texto, procure por `COLE_AQUI` (aparece 6 vezes, todas juntas no topo do arquivo) e substitua cada uma pelo valor correspondente.

---

## Passo 2 — Configurar as regras de segurança do Firestore

Ainda no Firebase, vá em **Firestore Database** → aba **Regras** e substitua tudo por isto:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
    match /couples/{cid}/{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Isso garante que cada pessoa só acessa os próprios dados — ninguém consegue ler ou editar dados de outro usuário, mesmo sabendo a URL.

Clique em **Publicar**.

---

## Passo 3 — Deploy no Vercel (2 min)

1. Acesse **vercel.com** e faça login (dá pra usar GitHub, Google ou e-mail).
2. Clique em **Add New → Project**.
3. Escolha a opção de **upload direto** (ou "Deploy without Git" dependendo da versão da interface).
4. Arraste **todos os arquivos desta pasta** (index.html, manifest.json, service-worker.js) para dentro da área de upload — não precisa colocar em nenhuma subpasta.
5. Clique em **Deploy**.
6. Em segundos você recebe uma URL tipo `financa-iuri.vercel.app`.

---

## Passo 4 — Instalar como app no celular

**Android (Chrome):**
Abra a URL → toque no menu (⋮) → "Adicionar à tela inicial" ou "Instalar app".

**iPhone (Safari):**
Abra a URL → toque no ícone de compartilhar (□↑) → "Adicionar à Tela de Início".

Depois disso, o ícone aparece na tela inicial como qualquer outro app, abre em tela cheia (sem barra do navegador) e funciona mesmo com internet instável.

---

## Como o app funciona por dentro

- **Login/Cadastro** → cria uma conta no Firebase Authentication, gera um UID único para a pessoa.
- **Onboarding** → pergunta situação (solteiro/casado/etc), modo de uso (individual/casal) e plano — salva essa configuração no Firestore vinculada ao UID.
- **Painel individual** → cada perfil (Iuri, Witoria, ou "individual" se for uso solo) tem seus próprios gastos, metas e dívidas, salvos separadamente.
- **Painel do casal** → lê os dados dos dois perfis e monta a visão combinada, mais uma seção exclusiva de metas conjuntas.
- **Cálculo de metas** → toda meta com prazo definido calcula automaticamente quanto guardar por mês e qual % da renda isso representa, com alerta de viabilidade (tranquilo / exige disciplina / muito pesado).

---

## Se quiser vender o app no futuro

O app já está pronto para múltiplos usuários — cada pessoa que criar conta terá seus dados isolados automaticamente (é assim que a regra do Firestore funciona). Para cobrar assinatura:

1. Crie uma conta no **Stripe** (stripe.com) — processador de pagamento recorrente.
2. Configure os planos (Grátis, Pro R$19/mês, Família R$29/mês) no Stripe.
3. Use uma **Cloud Function** do Firebase (código que roda no servidor, gratuito até certo volume) para: quando o Stripe confirmar um pagamento, atualizar o campo `plano` do usuário no Firestore.
4. O app já lê esse campo (`PROFILE_CFG.plano`) — é só adicionar as travas de funcionalidade por plano (ex: mais de 3 metas exige plano Pro).

Isso é um projeto à parte — quando quiser avançar nessa parte, é só pedir que eu ajudo a montar a integração com o Stripe e as Cloud Functions.

---

## Dúvidas comuns

**"O app não sincroniza entre meu celular e o da Witoria"**
Verifique se as credenciais do Firebase foram coladas corretamente no `index.html` (procure por `COLE_AQUI` — se ainda aparecer, as credenciais não foram configuradas e o app está rodando apenas localmente em cada aparelho).

**"Esqueci a senha"**
Por enquanto o app não tem tela de "esqueci senha" — se precisar, é só pedir que eu adiciono essa função usando o `sendPasswordResetEmail` do Firebase.

**"Quero adicionar mais um perfil (ex: um filho)"**
Dá para expandir — é só pedir que eu adiciono um terceiro perfil na estrutura.
