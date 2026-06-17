# 🎣 Laboratório Prático: Simulação de Phishing e Conscientização com GoPhish

## 1. INTRODUÇÃO
Este repositório tem o objetivo de documentar detalhadamente o meu processo de aprendizado na ferramenta *open source* **GoPhish**. O foco do projeto é compreender a mecânica de ataques de Engenharia Social para estruturar campanhas de simulação de e-mail phishing, coletar métricas de comportamento e aplicar melhorias na conscientização de usuários.

---

## 2. ARQUITETURA UTILIZADA
Para que o ambiente operasse de maneira isolada e segura, foi montada a seguinte estrutura de laboratório:

| Componente | Especificação Técnica | Função no Lab |
| :--- | :--- | :--- |
| **Sistema Atacante** | Kali Linux (VM em VirtualBox/VMware) | Hospedagem do servidor GoPhish |
| **Sistema Alvo** | Windows (VM em VirtualBox/VMware) | Cliente que recebe e interage com o teste |
| **Configuração de Rede** | Modo Bridge (ou Host-Only) | Garante comunicação direta entre a VM e o Host |
| **Ferramenta Principal**| GoPhish v0.X | Gerenciamento centralizado da campanha |

> ⚠️ **Nota de Segurança:** Todas as configurações foram realizadas em ambiente controlado e direcionadas estritamente para contas e máquinas de testes próprios.

---

## 3. PROCESSOS EXECUTADOS

### 3.1. Configuração do Perfil de Envio (*Sending Profile*)
Para simular o disparo das mensagens, foi estruturado um perfil de envio utilizando o protocolo SMTP.

*   **Host Utilizado:** `smtp.gmail.com:587` *(Uso de TLS para comunicação criptografada).*
*   **Autenticação:** Conta de testes dedicada para fins acadêmicos utilizando uma **Senha de Aplicativo (App Password)**, permitindo o bypass seguro do segundo fator de autenticação (2FA).
*   **Mascaramento de Cabeçalho (*SMTP From*):** O cabeçalho foi configurado simulando um remetente institucional (`suporte@exemplo.com.br`). Isso simula como atacantes tentam enganar usuários e serve para validar se as ferramentas de proteção de e-mail bloqueiam ou alertam sobre a discrepância do domínio.

### 3.2. Criação do Modelo de E-mail (*Email Template*)
O próximo passo consistiu na criação do e-mail que seria enviado aos alvos de teste, utilizando gatilhos de urgência comuns em ataques reais.

*   **Links Rastreáveis:** Foi utilizada a tag dinâmica nativa do GoPhish `{{.URL}}` inserida diretamente no hiperlink do corpo do texto. Essa tag gera um link exclusivo para cada destinatário, permitindo mapear quem interagiu com a mensagem.
*   **Formatação HTML:** O corpo do e-mail foi editado em HTML básico para replicar a identidade visual de comunicados internos legítimos (como alertas de segurança ou recadastramento obrigatório).

### 3.3. Desenvolvimento da Página de Destino (*Landing Page*)
A *Landing Page* é a página falsa para onde o usuário é direcionado ao clicar no link simulado.

*   **Clonagem de Interface:** Utilizou-se a função *Clone Page* do GoPhish para importar a interface visual de uma tela de login real.
*   **Captura de Métricas:** Ativou-se a opção de capturar a submissão de dados (`Capture Submitted Data`).
    *   *Nota:* O GoPhish apenas registra o evento de submissão para comprovar a falha de segurança no relatório, sem armazenar dados confidenciais em texto claro.
*   **Redirecionamento:** Após clicar em "Entrar", o usuário é redirecionado para a página legítima do serviço ou para um portal de treinamento de segurança corporativo.

### 3.4. Execução e Monitoramento da Campanha
Com todos os módulos vinculados, a campanha foi disparada através do menu `Campaigns`. O GoPhish permitiu o monitoramento em tempo real através dos seguintes status gerados no painel:

1. **Email Sent:** Mensagem disparada com sucesso pelo servidor SMTP.
2. **Email Opened:** O usuário abriu a mensagem na caixa de entrada.
3. **Clicked Link:** O usuário clicou no link malicioso simulado.
4. **Submitted Data:** O usuário preencheu e enviou dados na página falsa.

---

## 4. RESULTADOS E APRENDIZADOS
A execução deste laboratório demonstrou de ponta a ponta a mecânica de uma campanha de phishing. A coleta dessas métricas serve como base fundamental para equipes de segurança defensiva (Blue Team) e analistas de conscientização para:

*   Mapear quais setores ou perfis de colaboradores precisam de reforço em treinamentos de engenharia social.
*   Validar se os filtros anti-spam da organização estão retendo e-mails com domínios mascarados.
*   Medir a resiliência humana da empresa frente a ameaças digitais modernas.
