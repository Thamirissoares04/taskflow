TaskFlow
Aplicativo mobile de gerenciamento de tarefas desenvolvido em React Native com Expo e TypeScript.

Integrantes

Thamiris Almeida Soares da Silva — RM559155

Werbeth Kauan Aires Nunes — RM559067


Sobre o App
O TaskFlow é um app de gerenciamento de tarefas que permite ao usuário criar, editar, visualizar e remover tarefas de forma simples e intuitiva, com armazenamento local e suporte a tema claro e escuro.

Funcionalidades
Autenticação

Login com usuário e senha
Sessão persistida com AsyncStorage (permanece logado ao reabrir o app)
Logout limpa os dados da sessão
admin → redireciona para Configurações
user → redireciona para Home

Credenciais de teste: admin / 123 e user / 123
Tarefas (CRUD completo)

Criar tarefa com título, descrição, status, prioridade e categoria
Listar todas as tarefas em cards
Editar qualquer campo da tarefa
Excluir com confirmação
Filtrar por status: Todas, Pendente, Em Andamento, Concluída
Dados salvos localmente com AsyncStorage

Tela Home

Saudação personalizada com nome do usuário
Resumo de tarefas (total, pendentes, em andamento, concluídas)
Frase motivacional do dia consumida via API externa (DummyJSON)

Configurações

Alternar entre tema claro e escuro (salvo no AsyncStorage)
Preferência de tratamento: Sr., Sra., Srta., Nenhum
Informações do perfil do usuário


Como Rodar

Instalar dependências: npm install
Iniciar o projeto: npx expo start
Escanear o QR code com o app Expo Go no celular

Celular e PC devem estar na mesma rede Wi-Fi.

Tecnologias
React Native, Expo SDK 55, TypeScript, React Navigation (Stack + Bottom Tabs), AsyncStorage, Context API, Fetch API (DummyJSON)
