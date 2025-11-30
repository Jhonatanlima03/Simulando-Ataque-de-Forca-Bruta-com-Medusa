# Simulando-Ataque-de-Força-Bruta-com-Medusa
Projeto desenvolvido para o Bootcamp DDio.me Santander - Cibersegurança 2025 , com objetivo de simular um ataque de Brute Force, no Kali linux e a ferramenta Medusa em um ambiente vulneravel.
Desafio do Curso de Cibersegurança Santander 2025 – Simulação de Ataque de Força Bruta com Medusa

Este desafio prático foi fundamental para reproduzir cenários reais em que a segurança de sistemas é comprometida por falhas simples de configuração e por erros humanos. As capturas de tela e arquivos anexados neste repositório ilustram a execução dos módulos descritos a seguir.

1. Módulos Práticos Desenvolvidos

O projeto teve como foco a exploração de vulnerabilidades em ambientes controlados (Metasploitable 2 e DVWA), abrangendo as seguintes etapas:

• Acesso a Ambientes Vulneráveis

Conexão e análise da máquina Metasploitable 2, utilizada como alvo seguro para exercícios de intrusão.

• Ataques de Força Bruta e Dicionário

Criação e utilização de wordlists e listas de usuários.

Execução de ataques de força bruta em formulários de autenticação web.

Uso da ferramenta Medusa para realizar password spraying, testando combinações entre contas e senhas fracas ou padrões.

• Ataque em Cadeia e Enumeração

Implementação de um ataque encadeado envolvendo a enumeração do protocolo SMB.

Validação de acesso com smbclient para identificar compartilhamentos ativos e coletar informações sensíveis, simulando um ambiente corporativo configurado inadequadamente.

2. Reflexões e Considerações

O grande destaque deste desafio é a clara percepção de como pequenos descuidos podem gerar brechas de segurança severas. O êxito dos ataques demonstra pontos críticos:

🚨 Vulnerabilidades Identificadas

• Serviços Expostos e Mal Configurados
A facilidade em acessar serviços como FTP e SMB, além de aplicações web vulneráveis, evidencia falta de configurações mínimas de segurança.

• Senhas Frágeis ou Repetidas
A obtenção de credenciais via ataques de dicionário ou spraying valida o risco do uso de senhas previsíveis e reutilizadas.

• Padrões Evidentes e Não Auditados
A ausência de revisões de segurança permite que padrões simples sejam explorados rapidamente.

✅ Recomendações de Mitigação

Para reduzir ou eliminar as vulnerabilidades observadas, é essencial adotar uma postura de defesa contínua, incluindo:

• Políticas Rigorosas de Senhas e Autenticação
Aplicação obrigatória de senhas fortes, complexas e exclusivas, aliada à implementação de MFA em todos os serviços relevantes.

• Monitoramento e Detecção Inteligente
Investimento em sistemas capazes de identificar tentativas suspeitas, com bloqueio automático baseado em falhas consecutivas.

• Auditorias de Segurança Constantes
A segurança precisa ser tratada como um processo contínuo. Testes regulares com ferramentas de simulação ajudam a identificar vulnerabilidades antes que sejam exploradas.

Em síntese, este desafio reforça como falhas humanas e descuidos organizacionais abrem portas para ataques. A conclusão é clara: uma segurança eficiente começa na atenção aos detalhes fundamentais.
