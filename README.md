# LabDioAzureIdentidadeAcessoSeguran-a
Lab: Identidade, Acesso e Segurança no Azure (Microsoft Entra ID)
Montar um ambiente seguro no Azure usando Microsoft Entra ID (antigo Azure AD), aplicando boas práticas de gerenciamento de identidade, controle de acesso (RBAC), autenticação multifator (MFA) e políticas de acesso condicional.

---

## Pré-requisitos
- Conta Microsoft com acesso ao Azure (gratuita ou paga)
- Acesso ao portal do Azure: [https://portal.azure.com](https://portal.azure.com)

---

## Passo a Passo

### 1. Criar Diretório Microsoft Entra ID (Azure AD)
- Acesse o portal do Azure e procure por **Microsoft Entra ID**
- Clique em **+ Criar um diretório**
- Preencha:
  - Nome da organização: `LabIdentidadeHumberto`
  - Domínio inicial: `labhumberto.onmicrosoft.com`
  - País: Brasil
- Clique em **Revisar + Criar** e depois em **Criar**
- No canto superior direito, troque para o diretório criado em **Alternar diretório**

---

### 2. Criar Usuários e Grupos
- Vá em **Microsoft Entra ID > Usuários > Novo usuário**
- Crie um usuário:
  - Nome: `AnalistaTI`
  - Nome de usuário: `analista@labhumberto.onmicrosoft.com`
  - Senha gerada automaticamente
- Salve a senha temporária para login inicial
- Para criar um grupo:
  - Vá em **Grupos > Novo grupo**
  - Tipo: Segurança
  - Nome: `Grupo_Tecnologia`
  - Adicione o usuário criado ao grupo

---

### 3. Aplicar Controle de Acesso com RBAC
- Crie um grupo de recursos no Azure:
  - Vá em **Grupos de recursos > Criar**
  - Nome: `lab-identidade`
  - Região: Brasil Sul
- Vá para o grupo de recursos criado
- Clique em **Controle de acesso (IAM) > + Adicionar > Adicionar atribuição de função**
- Escolha a função `Leitor`
- Atribua ao grupo `Grupo_Tecnologia`

---

### 4. Ativar Autenticação Multifator (MFA)
- Acesse **Microsoft Entra ID > Usuários > Configurações de autenticação multifator**
- Clique em **Gerenciar configurações de usuário**
- Selecione o usuário `AnalistaTI`
- Ative a MFA para ele
- No próximo login, o usuário deverá configurar o app Microsoft Authenticator

---

### 5. Criar Política de Acesso Condicional
- Vá em **Microsoft Entra ID > Segurança > Acesso Condicional > Nova política**
- Nome: `Bloquear acesso de fora do Brasil`
- Defina os usuários/grupos afetados (ex.: `AnalistaTI` ou `Grupo_Tecnologia`)
- Configure a condição de localização:
  - Incluir: Qualquer local
  - Excluir: País Brasil
- Defina a concessão para **Bloquear acesso**
- Ative e crie a política

---

### 6. Criar Identidade Gerenciada e Key Vault (Opcional Avançado)
- Crie uma Máquina Virtual (VM) e ative a **identidade gerenciada** nela
- Crie um **Azure Key Vault**
- Configure políticas de acesso no Key Vault para permitir que a VM acesse segredos
- Isso elimina a necessidade de armazenar credenciais em código
