
# Visão Geral

Este é um aplicativo Flutter que escuta e exibe notificações recebidas no dispositivo em tempo real.

# Estilo e Design

O aplicativo utilizará o Material Design, com um esquema de cores simples e uma interface limpa. A tela principal exibirá uma lista de notificações, com cada item da lista mostrando o título, o conteúdo e o horário da notificação.

# Recursos

- **Escuta de Notificações em Tempo Real:** O aplicativo usará o pacote `notification_listener_service` para escutar as notificações recebidas.
- **Exibição de Notificações:** As notificações serão exibidas em uma lista rolável.
- **Solicitação de Permissão:** O aplicativo solicitará a permissão necessária para acessar as notificações do dispositivo.

# Plano

1.  **Adicionar Dependências:** Adicionar `notification_listener_service` ao `pubspec.yaml`.
2.  **Criar a Interface do Usuário:** Projetar a interface do usuário para exibir a lista de notificações.
3.  **Implementar a Lógica de Escuta de Notificações:** Configurar o `notification_listener_service` para receber notificações.
4.  **Solicitar Permissões:** Implementar a lógica para solicitar permissão ao usuário.
5.  **Exibir Notificações:** Atualizar a interface do usuário com as novas notificações recebidas.
