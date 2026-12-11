---
title: Perguntas frequentes sobre Adobe Commerce na infraestrutura em nuvem
description: Encontre respostas para perguntas comuns sobre a Adobe Commerce na infraestrutura em nuvem, incluindo atualizações de serviço, manutenção, backups, dimensionamento e suporte.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## Perguntas frequentes sobre Adobe Commerce na infraestrutura em nuvem

Encontre respostas para perguntas comuns sobre atualizações de serviço, manutenção, capacidade e conectividade para o Adobe Commerce na infraestrutura em nuvem. Os requisitos e o tempo de inatividade potencial variam de acordo com o projeto, o ambiente e a alteração solicitada. Confirme qualquer janela de manutenção necessária e as próximas etapas com o Suporte da Adobe Commerce antes de fazer alterações.

### &#x200B;1. Solicitando e programando alterações

#### Como faço para solicitar uma instalação ou atualização de serviço?

Para Preparo e produção profissionais, envie um tíquete de suporte da Adobe Commerce com:

- Seu projeto e ambiente.
- O serviço a ser alterado, como MariaDB, Redis/Valkey, OpenSearch ou RabbitMQ, e a versão solicitada.
- Os arquivos de configuração do projeto atualizados.
- Para Produção, sua janela de manutenção preferida em UTC.

O Adobe lida com a mudança no lado da infraestrutura. Sua equipe deve atualizar `.magento/services.yaml` e `.magento.app.yaml` conforme necessário e, em seguida, implantar a configuração de projeto para que a alteração entre em vigor.

Consulte [Configurar serviços](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### Posso programar uma alteração no serviço Pro Staging com antecedência?

Não. As alterações de armazenamento temporário do Pro são tratadas sob demanda, não programadas antecipadamente como Produção.

#### Quanto aviso é necessário para uma atualização do serviço Pro Production?

Avise o Adobe Infrastructure pelo menos 48 horas úteis.

- Solicite a janela de manutenção de sua preferência em UTC.
- Aguarde a confirmação final do Suporte da Adobe antes de considerar a alteração agendada.
- A Adobe recomenda o modo de manutenção durante a alteração.

Consulte [Práticas recomendadas para serviços de atualização](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### &#x200B;2. Upgrades de serviços e responsabilidades de aplicativos

#### O que o Adobe atualiza e o que minha equipe atualiza?

A Adobe atualiza serviços de infraestrutura, como MariaDB, Valkey/Redis, OpenSearch e RabbitMQ em preparo e produção profissionais. Para atualizações de versão de serviço, também atualize `.magento/services.yaml` com as versões de destino. No armazenamento temporário e na produção do Pro, alterar esse arquivo sozinho não aplica a alteração da versão do serviço. Consulte o [.magento/services.yaml exemplo](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Sua equipe gerencia a versão do PHP até `.magento.app.yaml` e as dependências do Composer até `composer.json` e `composer.lock`, incluindo atualizações de dependências. Sua equipe também é responsável por atualizar o aplicativo e as extensões do Commerce e implantar as alterações necessárias na configuração do aplicativo e do projeto.

Antes de atualizar um serviço em produção, teste a atualização em um ambiente que não seja de produção, como o Pro Staging.

#### É possível fazer upgrade de vários serviços de uma só vez?

Sim. Vários serviços, como MariaDB, Redis/Valkey, OpenSearch e RabbitMQ, podem ser atualizados em uma janela de manutenção de Produção.

- O pedido depende da compatibilidade da versão.
- Algumas atualizações de banco de dados exigem uma atualização do sistema operacional primeiro.
- Teste a alteração combinada no Pro Staging e confirme o plano de produção e a janela de manutenção com o Suporte da Adobe.

Consulte [Atualizar versão do Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### Posso atualizar os serviços na Integração Pro sozinho?

Sim. As atualizações de serviço na Integração Pro são de autoatendimento.

1. Atualize as versões do serviço em `.magento/services.yaml`.
1. Faça as alterações necessárias em `.magento.app.yaml`.
1. Confirme e implante as alterações nesse ambiente de integração.

Usar versões de serviço compatíveis com sua versão do Adobe Commerce.

#### Uma atualização do RabbitMQ preservará as mensagens em fila?

Não. Não há garantias de que as mensagens pendentes sobreviverão a uma atualização do RabbitMQ e talvez seja necessário recriar as próprias filas. Antes da atualização, deixe os consumidores concluírem o processamento para que as filas fiquem vazias, ative o modo de manutenção e interrompa o cron para que nenhuma nova mensagem seja adicionada. Após a atualização, reimplante o ambiente para recriar as filas e, em seguida, confirme se os consumidores estão executando e processando as mensagens novamente.

#### Uma atualização do OpenSearch preservará os dados de pesquisa?

Seus dados de catálogo e produto estão seguros porque estão armazenados no banco de dados do Commerce, não no OpenSearch. Os índices de pesquisa, no entanto, não são transferidos de forma confiável e devem ser recriados com um reindexação completo após a atualização. Até que a reindexação seja concluída, os produtos podem estar ausentes dos resultados de pesquisa e categoria, portanto, agende a atualização e a reindexação fora do horário de pico. O tempo de reindexação depende do tamanho do catálogo, de minutos para catálogos pequenos a algumas horas para catálogos grandes.

Consulte [Configurar o serviço OpenSearch](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### Minhas sessões e meu cache serão mantidos ao mudar de Redis para Valkey?

Não. Trate o switch como uma criação de cache novo. Não há garantias de que os dados existentes de cache e de sessão serão mantidos, e os usuários serão desconectados após a migração. Planeje a alteração para uma janela de tráfego baixo.

Consulte [Configurar o serviço Valkey](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### &#x200B;3. Tempo de inatividade e preparação de atualização

#### O tempo de inatividade zero é garantido?

Não. A Adobe não garante tempo de inatividade zero para atualizações de serviço. Planeje uma janela de manutenção que permita tempo para a alteração, a implantação, qualquer reindexação e validação necessárias.

#### Quem deve estar disponível durante uma atualização de produção?

Um engenheiro de sua equipe ou parceiro de implementação deve permanecer on-line e disponível durante toda a janela programada de atualização de produção para coordenar com o suporte da Adobe, ativar o modo de manutenção e implantar conforme necessário e validar fluxos de trabalho críticos de aplicativos e negócios. Agendar durante um período de tráfego baixo ou ativar o modo de manutenção não substitui esse requisito.

Consulte [Disponibilidade do cliente durante atualizações](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### A vitrine e o Administrador continuarão disponíveis?

Para alterações planejadas de serviço, ative o modo de manutenção antes do início do trabalho, conforme coordenado com o Suporte da Adobe. Enquanto o modo de manutenção estiver habilitado, os clientes não poderão acessar a loja. O acesso de administrador também pode ser afetado por reinicializações ou implantações de serviço. Confirme o impacto esperado com o Suporte da Adobe. Após a alteração, valide a loja, o administrador e os workflows críticos antes de desabilitar o modo de manutenção.

#### Quanto tempo levará um upgrade de serviço?

Não há duração de atualização garantida. As estimativas a seguir podem ajudar você a planejar:

- **Backup do banco de dados:** aproximadamente de 30 minutos a 1,5 hora, dependendo do tamanho do banco de dados.
- **Uma atualização de serviço de Produção, como MariaDB:** aproximadamente de 1 a 1,5 hora em modo de manutenção.
- **Uma alteração de serviço combinada envolvendo MariaDB, Redis/Valkey, OpenSearch e RabbitMQ:** pode levar várias horas em uma janela de manutenção. Sua equipe gerencia qualquer alteração de versão do PHP, atualizações de dependência do Composer, atualizações de aplicativos e extensões do Commerce e alterações necessárias na configuração do projeto, coordenando a implantação com a alteração do serviço.
- **Uma atualização do sistema operacional, se necessária:** aproximadamente 1 hora por nó. O modo de manutenção pode precisar ser iniciado de 2 a 3 horas antes.

São estimativas, não garantias. Use o tempo da atualização de Preparo para ajudar a planejar a Produção. As atualizações do serviço de produção exigem aviso prévio; consulte os [requisitos de agendamento](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) acima.

#### O que devo fazer após uma atualização de serviço?

Verifique se `.magento/services.yaml` reflete as versões de serviço atualizadas e se `.magento.app.yaml` contém as alterações necessárias de relação ou de configuração de aplicativo. Se você já atualizou esses arquivos para a solicitação de atualização, verifique se eles correspondem à alteração concluída.

Implante o ambiente depois que o Adobe concluir a alteração do serviço, mesmo que a versão do aplicativo do Commerce não tenha sido alterada. Para OpenSearch, planeje uma reindexação completa. Para RabbitMQ, reimplante para reinicializar as filas de mensagens. Em seguida, peça à sua equipe para testar a loja, o administrador e os fluxos de trabalho de aplicativos críticos antes de considerar a atualização como concluída.

Consulte [Atualizar versão do Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### &#x200B;4. Manutenção do sistema operacional

Esta seção descreve o processo padrão de manutenção do sistema operacional de infraestrutura em nuvem. Os clientes do AMS seguem um processo diferente, em vigor desde maio de 2026. Alguns projetos do Ultimate podem seguir o processo do AMS por exceção; isso é específico do projeto e não deve ser considerado. Confirme o processo aplicável, a programação e a linha do tempo de notificação para seu projeto com o Suporte da Adobe Commerce.

#### Como são realizados os upgrades dos sistemas operacionais?

No processo padrão, o Adobe executa atualizações de rotina do sistema operacional, do pacote dependente do SO, de serviços secundários e de segurança. O tempo e o aviso prévio dependem do processo e do ambiente aplicáveis; o suporte da Adobe confirma a janela de manutenção do seu projeto.

- As atualizações de armazenamento temporário e produção são agendadas separadamente.
- A duração da atualização depende do processo aplicável, da configuração do projeto e do tamanho do cluster; o suporte da Adobe confirmará a estimativa para o seu projeto.
- A duração total depende do tamanho do cluster.

#### Serei notificado sobre uma atualização do sistema operacional?

O proprietário da conta da nuvem recebe uma notificação por email com antecedência. O prazo de entrega da notificação aplicável depende da oferta e do ambiente; confirme o aviso esperado e as comunicações de conclusão com o suporte da Adobe.

#### Posso ignorar ou reprogramar uma atualização do sistema operacional?

É necessária uma manutenção de rotina. Se a data proposta apresentar um conflito, entre em contato com o Suporte da Adobe para discutir se uma programação diferente está disponível; as opções dependem do processo aplicável e não são garantidas.

#### Quais pacotes são atualizados?

Por motivos de segurança, a Adobe não compartilha os detalhes específicos do pacote. Todas as atualizações são validadas em relação aos requisitos de sistema da Adobe Commerce.

Consulte [Requisitos do sistema](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/installation-guide/system-requirements).

### &#x200B;5. Backups e recuperação

#### Uma atualização de serviço pode ser revertida sob demanda?

Um downgrade ou reversão não é padrão e é considerado um último recurso. A Adobe analisa se é tecnicamente viável e apropriado após avaliar os riscos e o plano de recuperação; envia um tíquete de suporte para discutir as opções. Um serviço de banco de dados com downgrade começa vazio, portanto, sua equipe deve restaurar os dados de um despejo ou backup de banco de dados criado pelo cliente. Antes de atualizar, crie e valide os backups de banco de dados e código e ative o modo de manutenção coordenado com o Suporte da Adobe.

Consulte [Backup (instantâneo) na nuvem: Perguntas frequentes](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### Como criar um backup manual?

Para a integração do Starter e do Pro, crie um backup manual a partir do Cloud Console ou um instantâneo da CLI da nuvem. Você deve ter uma [Função de administrador](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/project/user-access) para o ambiente. Um backup manual pode ser restaurado em sete dias.

Para Preparo e Produção Pro, crie um dump de banco de dados quando precisar de um backup manual separado do banco de dados. Sua equipe é responsável por criar e restaurar despejos de banco de dados; a Adobe/Platform não executa essas operações de despejo/restauração gerenciadas pelo cliente. Consulte [Fazer backup do banco de dados](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

Você também pode fazer backup do código diretamente nos clusters Pro Staging e Production. O comando abaixo cria um arquivo compactado em `var/support` dos caminhos de aplicativo e projeto listados, enquanto exclui `pub/media`. Ele não faz backup do banco de dados; crie um dump de banco de dados separado quando necessário. Revise os caminhos e exclusões incluídos para seu projeto antes de depender do arquivamento. Execute o comando no terminal, ajustando-o para pastas ou caminhos que deseja incluir ou excluir:

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

Consulte [Gerenciamento de backup](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### Como posso solicitar a restauração de um backup automático?

Quando um backup de recuperação de desastres estiver disponível para preparo ou produção profissionais, abra um caso de suporte da Adobe Commerce para solicitar a recuperação. Inclua a ID do projeto, o ambiente, a data e hora do backup solicitadas em UTC e o motivo da recuperação. O Suporte da Adobe analisará a solicitação, confirmará os detalhes de backup disponíveis e coordenará a recuperação. Esses backups de recuperação de desastres não substituem seu próprio backup pré-upgrade validado.

#### Quanto tempo leva um backup ou uma restauração do banco de dados?

O tempo necessário para um dump de banco de dados depende do tamanho e do ambiente do banco de dados. Agende despejos de Produção fora do horário de pico e aguarde tempo suficiente para a conclusão. Durante um despejo, o aplicativo é colocado no modo de manutenção, os consumidores da fila param e os trabalhos cron são desabilitados. Planeje manter essas funções pausadas até que o despejo seja concluído.

Para restaurações manuais de snapshots elegíveis, a Experience League fornece exemplos que variam de cerca de uma hora para um banco de dados de 60 GB a cinco horas para um banco de dados com mais de 200 GB. Essas são estimativas de restauração, não garantias e a restauração manual de instantâneos não está disponível para preparo ou produção profissional.

Consulte [Fazer backup do banco de dados](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### &#x200B;6. Capacidade, armazenamento e dimensionamento automático

#### Meu ambiente de integração está lento. Posso aumentar sua capacidade?

Se você usa um ambiente de Integração Pro de tamanho padrão, é possível solicitar uma atualização para a Integração aprimorada por meio do Suporte da Adobe Commerce.

A Integração aprimorada oferece mais recursos, mas pode não resolver todos os problemas de desempenho. O benefício depende dos requisitos de recursos do aplicativo. Para conhecer as práticas de desempenho do ambiente de integração, consulte [Orientação do ambiente de integração](https://experienceleague.adobe.com/pt-br/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

Consulte [solicitação de aprimoramento do Ambiente de Integração](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### O que é um upsize para Preparo e Produção Profissionais?

O processo de upsize descrito aqui se aplica à capacidade de cluster de produção e de preparo profissional. Para Integração Pro, use a solicitação de Integração aprimorada descrita acima. Um upsize aumenta o vCPU e o tamanho de um cluster existente; ele não adiciona nós. Upgrades maiores precisam de aprovação adicional antes que o Adobe possa fazer a alteração, o que pode adicionar tempo. Portanto, envie a solicitação o mais rápido possível.

#### Como faço para solicitar um aumento temporário do vCPU?

Envie um tíquete de suporte com:

- O ambiente.
- O tamanho do target, se conhecido.
- A data e a hora de início e término em UTC.

O Adobe programa o aumento e o retorno para o tamanho original e solicita sua confirmação.

#### Como me preparar para um pico de tráfego sazonal ou de feriados?

Solicite capacidade adicional bem antes do evento. Envie um tíquete de suporte com a capacidade de destino solicitada em vCPU ou tamanho de cluster, o ambiente e as datas e horas de início e término solicitadas em UTC. Inclua o tráfego esperado e os detalhes do evento para ajudar a Adobe a avaliar a solicitação. A Adobe coordena e aplica o aumento temporário e, em seguida, programa a devolução para a capacidade original. O aumento usa a capacidade excedente licenciada.

Um aumento de capacidade planejado é tratado como uma solicitação P2, não como P1. Se precisar estender o aumento, solicite uma data de término posterior antes que a data de término existente seja atingida.

#### Como habilitar o dimensionamento automático?

A disponibilidade depende de sua arquitetura:

- **O dimensionamento automático horizontal** adiciona ou remove nós da Web. Ele requer arquitetura dimensionada, disponível para clusters Pro 48 ou superior.
- **O dimensionamento automático vertical** redimensiona os nós existentes. Ele está disponível no Pro padrão e na arquitetura escalonada.

Para solicitar a ativação, envie um tíquete de suporte com o motivo de contato **Solicitação de alteração de infraestrutura**. O Adobe habilita o dimensionamento automático em Preparo primeiro para testes de carga e depois em Produção em uma data e hora acordadas.

Quando o dimensionamento automático é ativado, o tráfego externo vem dos IPs do nó de serviço. Atualize as incluis na lista de permissões de terceiros de acordo. Continue a solicitar capacidade antes dos eventos de alto tráfego planejados.

Consulte [Arquitetura em escala](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) e [Dimensionamento automático](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### Quanto tempo leva a ativação de dimensionamento automático horizontal e o que aciona o dimensionamento?

O dimensionamento automático horizontal requer Arquitetura dimensionada, disponível para clusters Pro 48 ou superior. Solicitação de ativação por meio do Suporte da Adobe Commerce.

A ativação geralmente leva de 1 a 2 dias úteis. O Adobe o ativa no preparo primeiro para testes de carga e, em seguida, coordena a ativação da produção com você.

Uma vez habilitado:

- **Nós adicionados:** CPUs/núcleos em todos os nós da Web ativos têm 75% de capacidade em 1 minuto e o tráfego está aumentando 20% em 5 minutos consecutivos.
- **Nós removidos:** CPUs/núcleos em todos os nós da Web ativos são carregados a 60% por 20 minutos. Os nós são removidos na ordem em que foram adicionados.

Novos nós não estão disponíveis imediatamente após o acionamento de um evento de dimensionamento. Para picos de tráfego planejados, solicite capacidade antes do evento, em vez de depender do dimensionamento automático para reagir.

#### Como aumentar o armazenamento em disco ou em banco de dados?

O processo de solicitação depende do ambiente:

- **Preparo e Produção Pro:** envie um tíquete de Suporte com o ambiente, serviço (por exemplo, MySQL) e armazenamento adicional necessário.
- **Integração e Iniciador:** a alocação de disco é gerenciada na configuração do seu projeto.

Verifique primeiro o armazenamento contratado:

- **Dentro da sua alocação contratada:** nenhuma aprovação adicional é necessária.
- **Além da alocação contratada:** o custo adicional se aplica, e sua equipe de conta deve ajudar a aprovar o aumento.

Aumentos sucessivos de disco podem estar sujeitos a um período de resfriamento do AWS. Confirme o tempo com o Suporte da Adobe antes de solicitar outro aumento.

Consulte [Gerenciar espaço em disco](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### &#x200B;7. Domínios e certificados

#### Como adicionar um domínio?

Envie um tíquete de suporte com seus nomes de domínio e ambiente. Para Produção, concorde com a data, hora e fuso horário e especifique se o domínio antigo deve permanecer ativo para reversão.

Depois que o Adobe adicionar o domínio, configure o DNS com o tipo de registro necessário para cada nome de host. Você não precisa de ambos os tipos de registro para o mesmo nome de host:

- **Subdomínio, como `www.example.com`:**, usa um registro CNAME que aponta para `prod.magentocloud.map.fastly.net`.
- **Domínio apex ou raiz, como `example.com`:** use registros A apontando para `151.101.1.124`, `151.101.65.124`, `151.101.129.124` e `151.101.193.124`.

Se você estiver configurando o domínio apex e um subdomínio, configure o registro apropriado para cada um. Se a zona DNS tiver uma política CAA restritiva, ela deverá permitir Let&#39;s Encrypt para emitir o certificado.

Consulte [Lista de verificação de inicialização](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/launch/checklist).

#### Quanto tempo leva o provisionamento de certificados SSL?

A Adobe fornece um certificado Let&#39;s Encrypt validado pelo domínio para ambientes de armazenamento temporário Pro, produção Pro e produção de início. A validação de domínio e o provisionamento de certificado podem levar até 12 horas após os registros DNS necessários estarem em vigor. A Adobe recomenda concluir as atualizações de DNS vários dias antes do lançamento.

Para um domínio de produção que ainda não está ativo, solicite registros CNAME do desafio do ACME ao suporte da Adobe e adicione-os ao DNS antecipadamente. Isso permite que a Adobe valide a propriedade do domínio e prepare o certificado antes de rotear o tráfego direto para o domínio de produção. Coordene a alteração final do DNS e o tempo de inicialização com o Suporte e confirme a disponibilidade do certificado antes de direcionar o tráfego de produção.

Se a validação do certificado falhar, verifique se os registros DNS correspondem aos valores fornecidos pela Adobe. Se a zona DNS tiver uma política CAA restritiva, confirme se ela permite Let&#39;s Encrypt.

Consulte as [Perguntas frequentes sobre certificados SSL (TLS)](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### Posso usar meu próprio certificado SSL?

Sim. Obtenha o certificado do seu fornecedor de SSL usando uma CSR para o seu domínio.

Faça upload dos arquivos de certificado por SFTP para uma pasta do servidor que não seja acessível pela Web, como `var/ssl`, e forneça o caminho do arquivo em um tíquete de Suporte.

Não anexe arquivos de certificado ao ticket. Os arquivos anexados a um tíquete são considerados comprometidos.

- **Instalação:** geralmente em aproximadamente um dia útil, sem tempo de inatividade planejado.
- **Renovação:** renove mais de 30 dias antes da expiração. Caso contrário, a automação da Adobe substituirá o certificado personalizado por um certificado Let&#39;s Encrypt.
- **Certificados curinga:** com suporte somente como certificados personalizados.

Consulte [Informações de expiração do certificado SSL personalizado](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### &#x200B;8. Acesso e conectividade

#### Posso obter um usuário do banco de dados somente leitura?

Sim, para preparo e produção profissionais. Envie um tíquete de suporte com o ambiente e o uso pretendido.

#### Onde posso encontrar meus endereços IP de saída para um incluo na lista de permissões de terceiros?

Depende do meio ambiente. Para Integração, use os endereços IP regionais publicados em [Endereços IP regionais](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). Para preparo e produção profissionais, o tráfego de saída pode usar endereços de nó ou saída baseada em NAT por meio de nós de serviço ou principais, dependendo da arquitetura do projeto. Solicite ao Suporte da Adobe que confirme os endereços IP de saída aplicáveis ao seu ambiente antes de atualizar incluis na lista de permissões de terceiros. Se o dimensionamento automático estiver ativado, confirme se os IPs de nó de serviço também são necessários. Se precisar de ajuda, abra um Caso de suporte.

#### Por que estou recebendo erros 403 no Administrador?

Uma resposta 403 Proibida significa que a solicitação foi compreendida, mas o acesso foi negado. O status por si só não identifica qual camada negou a solicitação; possíveis origens incluem o aplicativo, controles de autenticação ou autorização, regras CDN/WAF ou outra camada da plataforma. Não trate o status sozinho como evidência de um problema de ACL do Fastly. Se a causa não estiver clara, envie um caso de suporte com o ambiente, o URL afetado, o horário da solicitação e qualquer solicitação ou ID de correlação.

#### Como configurar o AWS PrivateLink?

Envie um tíquete de suporte com a ID do projeto, a ID da conta da AWS, o nome do serviço do ponto de extremidade e as portas necessárias (por exemplo, 3306 para MySQL). A Adobe e sua equipe concluem cada lado da conexão e você aceita a conexão pendente. A configuração geralmente leva alguns dias úteis. Para obter os pré-requisitos e detalhes da configuração, consulte o [serviço PrivateLink](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### Como faço para obter acesso ao New Relic?

O proprietário da conta da New Relic do projeto concede acesso. Ser adicionado ao projeto na nuvem não fornece automaticamente acesso ao New Relic.

Peça ao proprietário da conta para adicioná-lo em **Administração** > **Gerenciamento de usuários** no New Relic.

- **Várias contas:** use o alternador de conta para selecionar a conta correta. Consulte [Várias contas encontradas ao fazer logon](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet não encontrado:** talvez o aplicativo não esteja habilitado ou o usuário tenha somente acesso Básico.
- **Projeto não configurado ou o proprietário da conta não pode acessá-lo:** entre em contato com o Consultor Técnico do Cliente Adobe (CTA) ou envie um tíquete de Suporte para obter assistência para configuração.

Consulte [Não é possível acessar o New Relic no projeto da Adobe Commerce Cloud](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### Posso obter acesso de sudo, raiz ou senhas do servidor?

Não. Os ambientes em nuvem são infraestruturas gerenciadas e o acesso é limitado às permissões do usuário do projeto. Se uma tarefa precisar de acesso elevado, envie um tíquete de suporte descrevendo-a e a Adobe fornecerá orientações sobre a abordagem compatível.

#### Um terceiro sem um usuário de projeto pode obter acesso SSH?

Não. O acesso SSH requer um usuário de projeto com uma função no ambiente. Se um fornecedor precisar apenas transferir arquivos, use sFTP.

Consulte [Conexões seguras](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### Por que não posso me conectar via SSH?

Verifique se o usuário foi adicionado ao projeto com uma função nesse ambiente e se a autenticação multifator está configurada. Se você acabou de adicionar a chave SSH ou o usuário, reimplante o ambiente.

Consulte [Acesso SSH negado após adicionar usuário ou chave SSH](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-34043).

### 9. Email (SendGrid)

#### Como configurar o envio de emails para o meu domínio?

Envie um tíquete de suporte com o domínio de envio e o endereço &quot;de&quot;. Para Preparo e produção profissionais, o Adobe fornece registros DNS (DKIM e SPF) para adicionar. Cada ambiente precisa de seus próprios registros.

#### Os emails não estão chegando. O que devo verificar?

Para Integração e Preparo de Início, use a configuração **Habilitar emails de saída** do Console da Nuvem: abra o projeto, vá para **Ambientes**, selecione o ambiente, abra **Configurar ambiente** e marque a opção de alternância. Essa configuração não controla o Pro Staging ou Production, em que o email de saída é ativado por padrão; o Cloud Console pode não refletir seu status real. Se precisar confirmar o status Pro, entre em contato com o Suporte da Adobe Commerce. Consulte [Configurar emails de saída](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Verifique se o endereço do remetente usa um domínio de sua propriedade e se os registros DNS do domínio do remetente estão configurados corretamente. Para Preparo e produção Pro, confirme se todos os registros de autenticação do SendGrid fornecidos pelo Suporte foram publicados no DNS.

No ambiente, envie uma mensagem de teste controlada para um endereço que você possa verificar e, em seguida, revise a caixa de entrada e a pasta de spam:

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

Em ambientes Pro, verifique se há erros de entrega em `/var/log/mail.log`, incluindo mensagens que indicam explicitamente que o máximo de créditos SendGrid foi excedido. Um envio bem-sucedido do aplicativo não confirma por si só o delivery da caixa de entrada.

Se o problema continuar, envie um tíquete de suporte com o ambiente, o endereço do recipient afetado, o assunto da mensagem e o tempo aproximado de envio. O suporte pode revisar os logs de atividade do SendGrid dos últimos 30 dias.

Consulte [Serviço de email do SendGrid](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/project/sendgrid) e [Configurar emails de saída](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### Posso obter logs de email dos últimos 30 dias?

Sim. Envie um tíquete de suporte com o ambiente e o intervalo de datas. O Suporte da Adobe extrai os logs de email e os compartilha com você.

#### Meus créditos do SendGrid podem ser redefinidos ou aumentados?

**Integração e Preparo**

O limite mensal publicado é de 12.000 emails para as ramificações de Integração e Armazenamento temporário. Os créditos são renovados automaticamente no primeiro dia de cada mês. Os créditos de preparo não podem ser aumentados.

**Produção**

A produção não tem limite mensal rígido, enquanto a reputação do remetente permanece em 95% ou mais. A alocação diária padrão é de 12.000 emails e pode aumentar com base no volume de envio recente. Se os emails de Produção forem rejeitados porque os créditos foram excedidos, envie um tíquete de Suporte com o erro de `/var/log/mail.log` e solicite um aumento. A aprovação depende da reputação do remetente e do tratamento da causa da cobertura de crédito.

**Tamanho da mensagem:** as mensagens estão limitadas a 30 MB no total. Mantenha os anexos abaixo de 10 MB.

Consulte [Emails não enviados quando os créditos do SendGrid forem excedidos](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-25701), [Limitação de arquivo do SendGrid](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation) e [Emails indo para spam](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-27596).

### &#x200B;10. Credenciais e implantações

#### Como faço para girar uma senha de banco de dados ou um token da API Fastly?

**Rotação planejada**

Solicite a alteração com pelo menos 48 horas de antecedência e forneça uma hora preferencial em UTC. No horário combinado, sua equipe prepara o ambiente para a manutenção e confirma a prontidão do caso. Depois que o Adobe girar a credencial, conclua a implantação necessária e as atualizações de configuração do Fastly Admin.

**Suspeita de comprometimento**

Notifique o Suporte da Adobe imediatamente e marque o caso como urgente. A Adobe girará a credencial o mais rápido possível sem o aviso planejado de 48 horas.

#### Minha implantação está paralisada ou o site está no modo de manutenção. O que devo fazer?

Uma implantação que ainda está em execução pode bloquear uma nova implantação, e você pode ver &quot;Aguardando a conclusão de outras atividades&quot;. Verifique o log de implantação e a atividade atual no Cloud Console. Se a atividade não puder ser cancelada por meio do Cloud Console, envie um tíquete de suporte com a ID da atividade e os detalhes de erro relevantes. Se a implantação permanecer paralisada ou o ambiente relatar manutenção planejada, entre em contato com o Suporte para obter orientação. Vários problemas podem fazer com que uma implantação seja paralisada, portanto, use o log de implantação e os detalhes da atividade para orientar o diagnóstico em vez de assumir um módulo ou estado de manutenção específico.

#### Como desativar tarefas cron?

Execute o seguinte antes do trabalho de manutenção, como a reindexação:

```bash
vendor/bin/ece-tools cron:disable
```

Quando terminar, execute:

```bash
vendor/bin/ece-tools cron:enable
```

Consulte [propriedade Crons](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### &#x200B;11. Obter suporte

#### Como reabrir um caso encerrado?

No prazo de 14 dias a contar do encerramento, responder ao caso.

#### Quando um caso pode ser encerrado?

O suporte pode encerrar um caso após tentativas de acompanhamento se você não responder dentro do prazo comunicado. O momento depende do contexto do caso e das próximas etapas acordadas com você. Isso é separado do processo automático de fechamento de casos; o cronograma depende do processo de caso aplicável, portanto, não presuma um temporizador universal de fechamento de três dias úteis.

#### Como faço para ser notificado sobre manutenção planejada?

Assine as notificações proativas em [status.adobe.com](https://status.adobe.com/pt-br/help/proactivesubscriptions) e selecione Adobe Commerce.
