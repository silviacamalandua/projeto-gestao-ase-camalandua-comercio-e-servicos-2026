# Controles e Políticas de Segurança da Informação

Projeto: Planejamento e especificação de um sistema de gestão e distribuição de tarefas — ASE Camalandua Comércio e Serviços
Natureza: propostas de segurança para um sistema futuro; não implementadas.

# 1. Objetivo e escopo
Definir medidas para proteger dados pessoais, registros de tarefas e funcionalidades do sistema proposto. A política considera três perfis: Administrador, Gerente e Funcionário, segundo responsabilidades e regras do projeto. As permissões concretas devem ser validadas contra os requisitos funcionais antes da implementação.

# 2. Políticas de identidade e acesso (IAM) — 20

1. Permitir acesso ao sistema somente para funcionários ativos.
2. Restringir a criação de novas contas aos perfis de Administrador e Gerente.
3. Limitar as alterações realizadas pelo Gerente, impedindo exclusão de contas, concessão de permissões elevadas e determinadas mudanças críticas de status.
4. Desativar as contas de funcionários desligados da empresa, preservando o histórico de atividades realizadas.
5. Bloquear temporariamente a conta após três tentativas consecutivas de login malsucedidas.
6. Encerrar automaticamente a sessão após determinado período de inatividade.
7. Exigir requisitos mínimos de complexidade para as senhas dos usuários.
8. Utilizar um processo seguro para recuperação e redefinição de senhas.
9. Validar as permissões de acesso no backend da aplicação e registrar tentativas de acesso não autorizado.
10. Manter registros de auditoria das principais ações realizadas pelos usuários, sem armazenar senhas, tokens ou outros dados secretos.
11. Aplicar o princípio do menor privilégio, concedendo a cada usuário somente os acessos necessários para exercer suas funções.
12. Exigir confirmação adicional e, quando necessário, justificativa para a realização de ações críticas.
13. Realizar revisões periódicas das permissões concedidas aos usuários.
14. Utilizar contas individuais e intransferíveis, proibindo o compartilhamento de credenciais entre funcionários.
15. Aplicar autenticação reforçada ou confirmação adicional para operações consideradas sensíveis.
16. Permitir acesso ao sistema somente por dispositivos previamente autorizados, quando aplicável.
17. Restringir o acesso ao sistema ao horário de funcionamento da empresa, permitindo exceções somente mediante autorização.
18. Limitar a quantidade de sessões simultâneas permitidas para uma mesma conta.
19. Exigir confirmação adicional para alterações em dados sensíveis relacionados às contas dos usuários.
20. Gerar notificações para eventos relevantes de segurança, como tentativas repetidas de login, bloqueios de conta, acessos suspeitos e alterações importantes de permissões.

# 3. Controles técnicos e administrativos complementares
Controle	Ameaças da Matriz GUT relacionadas	Aplicação proposta
Autorização no backend e checagem de vínculo com a tarefa	1, 2, 3, 4, 5, 20	Validar perfil, responsável e transições permitidas de status
Proteção de dados pessoais e controle de exportações	6, 19	Restringir acesso, exportação, logs e divulgação de dados
Validação de entradas e consultas parametrizadas	7	Evitar interpretações indevidas de entradas como comandos
Proteção de senhas e segredos	8, 10, 14	Hash adequado; configuração segura e segredos fora do código
Comunicação segura	9	Exigir HTTPS/TLS nos acessos e integrações
Controle de tentativas, sessões e desligamento	11, 12, 13	Bloqueio temporário, expiração, revogação e desativação
Tratamento seguro de erros	15	Não divulgar stack traces e detalhes internos ao usuário
Gestão de dependências	16	Revisão periódica de bibliotecas e correção de vulnerabilidades
Auditoria íntegra, restrita e sem segredos	17, 18, 19	Registrar autoria, horários, operação, objeto e resultado relevante


# 4. Regras de funcionamento do sistema proposto
- Cada tarefa terá um responsável designado; um funcionário pode ter várias tarefas atribuídas, mas apenas uma em Em andamento, conforme requisito definido.
- Fluxo de status: Pendente → Em andamento → Aguardando validação → Finalizada.
- Funcionário consulta e altera o andamento das próprias tarefas, nos limites permitidos.
- Gerente/Administrador realizam atribuições e acompanham atividades; a finalização depende da validação autorizada.
- Mudanças de permissões e cadastros devem respeitar as atribuições dos perfis.
# 5. Parâmetros ainda não definidos
Tempo de bloqueio temporário, prazo de expiração de sessão, número máximo de sessões simultâneas, revisões periódicas, critérios de dispositivo autorizado e autenticação reforçada precisam de especificação antes da implementação. A política de 'três tentativas' é a regra proposta no trabalho, não configuração aplicada.
# 6. Evidências esperadas em uma implementação futura
Testes de autenticação e autorização; testes do fluxo de status; configuração segura de TLS; evidências de logs saneados; registro de revogação de acessos; revisão de dependências e controle de alterações.

