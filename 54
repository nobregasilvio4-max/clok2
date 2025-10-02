import React, { useState } from 'react';
import { Dialog } from '@headlessui/react';
import { motion } from 'framer-motion';
import { X, LoaderCircle } from 'lucide-react';
import { Integration } from '../Views/IntegrationsView';
import toast from 'react-hot-toast';

interface IntegrationModalProps {
  isOpen: boolean;
  onClose: () => void;
  integration: Integration | null;
}

const IntegrationModal: React.FC<IntegrationModalProps> = ({ isOpen, onClose, integration }) => {
  const [isConnecting, setIsConnecting] = useState(false);

  if (!integration) return null;

  const handleConnect = () => {
    setIsConnecting(true);
    toast.loading(`Conectando com ${integration.name}...`, { id: 'connect-integration' });
    setTimeout(() => {
      setIsConnecting(false);
      toast.success(`Conexão com ${integration.name} estabelecida!`, { id: 'connect-integration' });
      onClose();
    }, 2000);
  };

  const Icon = integration.icon;

  return (
    <Dialog open={isOpen} onClose={onClose} className="relative z-50">
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        className="fixed inset-0 bg-black/50 backdrop-blur-sm"
        aria-hidden="true"
      />

      <div className="fixed inset-0 flex items-center justify-center p-4">
        <Dialog.Panel as={motion.div}
          initial={{ scale: 0.9, opacity: 0 }}
          animate={{ scale: 1, opacity: 1 }}
          exit={{ scale: 0.9, opacity: 0 }}
          className="w-full max-w-md rounded-xl bg-slate-900 border border-slate-800"
        >
          <div className="flex items-center justify-between p-6 border-b border-slate-800">
            <Dialog.Title className="text-lg font-bold text-white flex items-center gap-3">
              <Icon className="text-primary-400" size={24} />
              Conectar com {integration.name}
            </Dialog.Title>
            <button onClick={onClose} className="text-slate-400 hover:text-white">
              <X size={20} />
            </button>
          </div>

          <div className="p-6 space-y-4">
            <p className="text-slate-300">
              Você está prestes a conectar sua conta {integration.name} ao CloakGhost. 
              Isto permitirá a sincronização de dados e a automação de tarefas.
            </p>
            <p className="text-sm text-slate-400">
              {integration.description}
            </p>
            <p className="text-sm text-slate-400">
              Ao continuar, você será redirecionado para a página de autorização do {integration.name} para conceder as permissões necessárias.
            </p>
          </div>

          <div className="p-6 bg-slate-950/50 rounded-b-xl flex justify-end gap-4">
            <button type="button" onClick={onClose} className="btn-secondary">Cancelar</button>
            <button 
              type="button" 
              onClick={handleConnect}
              disabled={isConnecting} 
              className="btn-primary flex items-center gap-2 min-w-[160px] justify-center"
            >
              {isConnecting ? (
                <>
                  <LoaderCircle size={16} className="animate-spin" />
                  Conectando...
                </>
              ) : (
                'Conectar Agora'
              )}
            </button>
          </div>
        </Dialog.Panel>
      </div>
    </Dialog>
  );
};

export default IntegrationModal;
