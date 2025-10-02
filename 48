import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { Plug, Cloud, MessageCircle, BarChart, Facebook, Code, CreditCard } from 'lucide-react';
import IntegrationModal from '../Integrations/IntegrationModal';

export interface Integration {
  name: string;
  icon: React.ElementType;
  description: string;
  category: string;
}

const integrations: Integration[] = [
  { name: 'Cloudflare', icon: Cloud, description: 'Sincronize zonas e regras de firewall.', category: 'CDN & Security' },
  { name: 'Google Ads', icon: BarChart, description: 'Proteja suas campanhas de cliques fraudulentos.', category: 'Marketing' },
  { name: 'Facebook Ads', icon: Facebook, description: 'Bloqueie tráfego de bots em seus anúncios.', category: 'Marketing' },
  { name: 'TikTok Ads', icon: Code, description: 'Valide o tráfego de suas campanhas no TikTok.', category: 'Marketing' },
  { name: 'Stripe', icon: CreditCard, description: 'Integre pagamentos e gerencie assinaturas.', category: 'Pagamentos' },
  { name: 'Appmax', icon: CreditCard, description: 'Gateway de pagamento focado no mercado brasileiro.', category: 'Pagamentos' },
  { name: 'Slack', icon: MessageCircle, description: 'Receba alertas de segurança em seus canais.', category: 'Notificações' },
  { name: 'Webhooks', icon: Code, description: 'Envie eventos para qualquer serviço externo.', category: 'Custom' },
];

const IntegrationsView: React.FC = () => {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [selectedIntegration, setSelectedIntegration] = useState<Integration | null>(null);

  const handleConnectClick = (integration: Integration) => {
    setSelectedIntegration(integration);
    setIsModalOpen(true);
  };

  return (
    <>
      <IntegrationModal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        integration={selectedIntegration}
      />
      <div className="p-4 md:p-6 space-y-6">
        <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
          <h1 className="text-3xl font-bold text-white mb-2">Integrações</h1>
          <p className="text-slate-400">Conecte o CloakGhost com as suas ferramentas favoritas.</p>
        </motion.div>

        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
          {integrations.map((integration, index) => {
            const Icon = integration.icon;
            return (
              <motion.div
                key={integration.name}
                initial={{ opacity: 0, scale: 0.9 }}
                animate={{ opacity: 1, scale: 1 }}
                transition={{ delay: index * 0.05 }}
                className="card flex flex-col text-center items-center p-8 hover:!bg-slate-800/50"
              >
                <div className="p-4 bg-primary-500/10 rounded-full mb-4">
                  <Icon className="text-primary-400" size={32} />
                </div>
                <h3 className="text-lg font-semibold text-white mb-1">{integration.name}</h3>
                <p className="text-sm text-slate-400 flex-grow mb-4">{integration.description}</p>
                <button 
                  onClick={() => handleConnectClick(integration)}
                  className="btn-secondary w-full mt-auto"
                >
                  Conectar
                </button>
              </motion.div>
            );
          })}
        </div>
      </div>
    </>
  );
};

export default IntegrationsView;
