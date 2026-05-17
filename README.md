# dio-azure8
entrega projeto azure

Identidade, acesso e segurança
ID do Microsoft Entra
Entra ID é o serviço de gerenciamento de identidades e acesso e baseado em nuvem do Microsoft Azure.
AD Local (Active Direct) sincroniza com MS Entra Connect <->Locatário do MS Entra ID<->Domínio gerenciado
Autenticação vs Autorização
Autenticação identifica a pessoa ou serviço buscando acesso a um recurso.
Solicita credenciais de acesso legítimo
Base para criar princípios de identifidade e controle de acessos seguros.
Autenticação Multifator
Algo que você sabe (senha)<->Algo que você possui (celular com MS Autenticator)<->algo que você é (Windows hello)
B2B e B2C MS Entra External ID
B2B:
Trazendo ID externas para acesso em um diretório diferenciado - diretório convidado.
B2C:
Traz ID externas com acesso dentro do seu diretório.
Acesso Condicional
Acesso a recurso através de sinais, como:
associação de usuário ou grupo, local do IP, dispositivo, aplicativo, detecção de risco.
IMPORTANTE TER O MFA para todos colaboradores.
Controle de acesso baseado em função
Permissão baseado em usuário e em recursos (RBAC - role bases access control)
Gerenciamento de acesso de granularidade fina
acesso somente ao que usuário precisa para trabalhar
Confiança Zero
Protege os ativos em qualquer lugar com uma POLÍTICA central.
Abordagem em camadas: físicas, identidade, perímetro, rede, computação, aplicativo, dados.
MS Defender para Nuvem
Serviço de monitoramento que fornece proteção contra ameaças no datacenters do Azure e locais.
Traz uma visão do que está certo e errado na empresa.
Serviço Trial.
