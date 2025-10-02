import { faker } from '@faker-js/faker';
import { RevenueData } from '../types';
import { Log, Alert, SupportTicket, DocumentationArticle, DocumentationCategory } from '../types/supabase';

export const generateRevenueData = (): RevenueData[] => {
  const months = ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 'Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez'];
  return months.map(month => ({
    name: month,
    receita: faker.number.int({ min: 5000, max: 25000 }),
  }));
};

export const generateLogs = (count: number): Log[] => {
    const logTypes = ['access-granted', 'bot-blocked', 'vpn-blocked', 'threat-blocked', 'geo-block'];
    return Array.from({ length: count }, (_, i) => ({
        id: i,
        created_at: faker.date.recent({ days: 7 }).toISOString(),
        type: faker.helpers.arrayElement(logTypes),
        description: faker.hacker.phrase(),
        ip_address: faker.internet.ip(),
        country_code: faker.location.countryCode(),
        user_id: faker.string.uuid(),
        domain_id: faker.string.uuid(),
        metadata: { userAgent: faker.internet.userAgent() }
    }));
};

export const generateAlerts = (count: number): Alert[] => {
    const severities = ['low', 'medium', 'high', 'critical'];
    const types = ['DDoS Attack', 'Brute Force', 'SQL Injection attempt', 'High Traffic Spike'];
    return Array.from({ length: count }, (_, i) => ({
        id: i,
        user_id: faker.string.uuid(),
        domain_id: faker.string.uuid(),
        created_at: faker.date.recent({ days: 3 }).toISOString(),
        type: faker.helpers.arrayElement(types),
        description: `Detected ${faker.hacker.adjective()} ${faker.hacker.noun()} on domain ${faker.internet.domainName()}`,
        severity: faker.helpers.arrayElement(severities),
        is_read: faker.datatype.boolean(),
        metadata: { source: 'firewall' }
    }));
};

export const generateSupportTickets = (count: number): SupportTicket[] => {
    const statuses = ['Open', 'In Progress', 'Closed'];
    const priorities = ['Low', 'Medium', 'High'];
    return Array.from({ length: count }, (_, i) => ({
        id: i,
        user_id: faker.string.uuid(),
        created_at: faker.date.recent({ days: 30 }).toISOString(),
        subject: faker.lorem.sentence(5),
        description: faker.lorem.paragraph(),
        status: faker.helpers.arrayElement(statuses),
        priority: faker.helpers.arrayElement(priorities)
    }));
};

const gettingStartedContent = `
## Bem-vindo ao CloakGhost 2.0!

Este guia irá ajudá-lo a configurar a sua conta e a proteger o seu primeiro domínio em minutos.

### Passo 1: Adicionar o seu Domínio

A primeira coisa que precisa de fazer é dizer ao CloakGhost qual domínio você quer proteger.

1.  Navegue até ao painel **Meus Domínios**.
2.  Clique no botão **"Adicionar Domínio"**.
3.  Insira o nome do seu domínio (ex: \`meusite.com\`) e clique em "Adicionar".

![Adicionando um domínio](https://img-wrapper.vercel.app/image?url=https://placehold.co/600x300.png/0f0f23/10b981?text=GIF+Adicionando+Domínio)

### Passo 2: Verificação do Domínio

Para provar que você é o proprietário do domínio, precisa de adicionar um registo TXT simples às suas configurações de DNS.

1.  Após adicionar o domínio, verá as instruções de verificação.
2.  Copie o valor do registo TXT fornecido.
3.  Vá ao seu provedor de DNS (Cloudflare, GoDaddy, etc.) e crie um novo registo TXT com o valor copiado.
4.  Aguarde alguns minutos e depois clique no botão **"Verificar"** no painel de domínios.

Uma vez verificado, o status do seu domínio mudará para **Ativo** e a proteção começará imediatamente.
`;

const protectionsContent = `
## Entendendo as Proteções

O CloakGhost oferece múltiplos níveis de proteção. Aqui explicamos o que cada um faz.

### Modos de Proteção

Para uma configuração rápida, pode escolher um dos nossos três modos pré-definidos:

*   **Permissive (Leve):** Bloqueia apenas os bots e ameaças mais óbvias. Ideal para sites que não querem arriscar bloquear utilizadores legítimos.
*   **Balanced (Equilibrado):** A nossa recomendação. Oferece uma excelente mistura de segurança e acessibilidade.
*   **Paranoid (Máxima):** Bloqueia tudo o que for remotamente suspeito. Use com cuidado, pois pode resultar em falsos positivos.

### Proteções Individuais

Pode personalizar o seu nível de proteção ativando ou desativando funcionalidades específicas:

*   **Geo-blocking:** Bloqueia visitantes de países que você especificar. Útil para evitar tráfego de regiões com alta atividade de bots.
*   **Detecção de VPN/Proxy:** Impede que os visitantes escondam a sua verdadeira localização. Essencial para evitar fraudes.
*   **Detecção de Bots:** Usa uma base de dados de User-Agents e padrões de comportamento para identificar e bloquear bots conhecidos.
*   **JavaScript Challenge:** Força o browser do visitante a executar um pequeno código JavaScript. A maioria dos bots simples não consegue fazer isto.

![Painel de Proteções](https://img-wrapper.vercel.app/image?url=https://placehold.co/600x350.png/0f0f23/e879f9?text=Painel+de+Proteções)
`;

const cloudflareContent = `
## Integrando com a Cloudflare

Conectar a sua conta Cloudflare ao CloakGhost desbloqueia funcionalidades poderosas e automatizadas.

### Porquê Integrar?

*   **Configuração Automática:** Adicione proteção aos seus domínios com um único clique.
*   **Regras de Firewall Sincronizadas:** As regras de bloqueio do CloakGhost são aplicadas diretamente no firewall da Cloudflare, bloqueando o tráfego antes mesmo de chegar ao seu servidor.
*   **Analytics Melhorado:** Obtenha dados de tráfego mais precisos.

### Como Conectar

1.  **Obtenha a sua API Key:**
    *   Faça login na sua conta Cloudflare.
    *   Vá para "My Profile" > "API Tokens".
    *   Crie um novo "Custom Token" com as permissões de "Zone:Read" e "Firewall:Edit".
    *   Copie o token gerado.
2.  **Insira a Key no CloakGhost:**
    *   Navegue até ao painel **Configurações** no CloakGhost.
    *   Cole a sua API Key no campo "Chave de API da Cloudflare".
    *   Preencha também o seu email da Cloudflare e o ID da conta.
    *   Clique em **"Salvar Alterações"**.

![Configurações da Cloudflare](https://img-wrapper.vercel.app/image?url=https://placehold.co/600x250.png/0f0f23/3b82f6?text=Configurações+da+Cloudflare)

Uma vez conectado, o status da API da Cloudflare no seu **Dashboard** mudará para "Conectado".
`;


export const generateDocs = (): { categories: DocumentationCategory[], articles: DocumentationArticle[] } => {
    const categories: DocumentationCategory[] = [
        { id: 1, name: 'Primeiros Passos', slug: 'getting-started', description: 'Comece a usar o CloakGhost' },
        { id: 2, name: 'Funcionalidades', slug: 'features', description: 'Conheça todas as ferramentas' },
        { id: 3, name: 'Integrações', slug: 'integrations', description: 'Conecte com outras ferramentas' },
        { id: 4, name: 'API', slug: 'api', description: 'Use a nossa API para automatizar' },
    ];
    const articles: DocumentationArticle[] = [
        { id: 1, category_id: 1, title: 'Guia de Início Rápido', slug: 'quick-start-guide', content: gettingStartedContent, created_at: new Date().toISOString(), updated_at: null },
        { id: 2, category_id: 2, title: 'Configurando as Proteções', slug: 'configure-protections', content: protectionsContent, created_at: new Date().toISOString(), updated_at: null },
        { id: 3, category_id: 3, title: 'Conectando com a Cloudflare', slug: 'connect-cloudflare', content: cloudflareContent, created_at: new Date().toISOString(), updated_at: null },
        { id: 4, category_id: 4, title: 'Autenticação na API', slug: 'api-auth', content: '### Gerando um Token\nNo seu painel de configurações, gere um novo token de API...', created_at: new Date().toISOString(), updated_at: null },
    ];
    return { categories, articles };
};
