import React, { useState } from 'react';
import { Dialog } from '@headlessui/react';
import { motion } from 'framer-motion';
import { supabase } from '../../lib/supabase';
import { useAuthStore } from '../../store/authStore';
import toast from 'react-hot-toast';
import { Globe, X } from 'lucide-react';

interface AddDomainModalProps {
  isOpen: boolean;
  onClose: () => void;
  onDomainAdded: () => void;
}

const AddDomainModal: React.FC<AddDomainModalProps> = ({ isOpen, onClose, onDomainAdded }) => {
  const [domainName, setDomainName] = useState('');
  const [loading, setLoading] = useState(false);
  const [step, setStep] = useState(1); // 1 for form, 2 for verification instructions
  const { user } = useAuthStore.getState().session || {};

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!user) {
      toast.error('Utilizador não autenticado.');
      return;
    }
    setLoading(true);

    const { error } = await supabase
      .from('domains')
      .insert({ name: domainName, user_id: user.id });

    if (error) {
      toast.error(error.message);
    } else {
      toast.success('Domínio adicionado! Siga os passos de verificação.');
      onDomainAdded();
      setStep(2);
    }
    setLoading(false);
  };
  
  const handleClose = () => {
    setDomainName('');
    setStep(1);
    onClose();
  }

  return (
    <Dialog open={isOpen} onClose={handleClose} className="relative z-50">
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
          className="w-full max-w-lg rounded-xl bg-slate-900 border border-slate-800"
        >
          <div className="flex items-center justify-between p-6 border-b border-slate-800">
            <Dialog.Title className="text-lg font-bold text-white">
              {step === 1 ? 'Adicionar Novo Domínio' : 'Verificação do Domínio'}
            </Dialog.Title>
            <button onClick={handleClose} className="text-slate-400 hover:text-white">
              <X size={20} />
            </button>
          </div>

          {step === 1 && (
            <form onSubmit={handleSubmit} className="p-6 space-y-4">
              <div>
                <label className="text-sm font-medium text-slate-300" htmlFor="domainName">Nome do Domínio</label>
                <div className="relative mt-1">
                    <Globe className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" size={18} />
                    <input 
                        id="domainName" 
                        type="text" 
                        value={domainName} 
                        onChange={(e) => setDomainName(e.target.value)} 
                        required 
                        className="input-field pl-10"
                        placeholder="exemplo.com"
                    />
                </div>
              </div>
              <div className="flex justify-end gap-4 pt-4">
                <button type="button" onClick={handleClose} className="btn-secondary">Cancelar</button>
                <button type="submit" disabled={loading} className="btn-primary disabled:bg-slate-600">
                  {loading ? 'A Adicionar...' : 'Adicionar Domínio'}
                </button>
              </div>
            </form>
          )}

          {step === 2 && (
            <div className="p-6 space-y-4">
                <p className="text-slate-300">Para verificar a propriedade de <strong>{domainName}</strong>, adicione o seguinte registo TXT às suas configurações de DNS:</p>
                <div className="space-y-2">
                    <div>
                        <label className="text-xs font-bold text-slate-400">Tipo</label>
                        <p className="p-2 bg-slate-800 rounded-md text-white font-mono">TXT</p>
                    </div>
                    <div>
                        <label className="text-xs font-bold text-slate-400">Host / Nome</label>
                        <p className="p-2 bg-slate-800 rounded-md text-white font-mono">@</p>
                    </div>
                    <div>
                        <label className="text-xs font-bold text-slate-400">Valor</label>
                        <p className="p-2 bg-slate-800 rounded-md text-white font-mono break-all">cloakghost-verification={user?.id}</p>
                    </div>
                </div>
                <p className="text-sm text-slate-400">Pode demorar alguns minutos até que as alterações de DNS se propaguem. Depois, clique em "Verificar" no painel de domínios.</p>
                <div className="flex justify-end pt-4">
                    <button onClick={handleClose} className="btn-primary">Entendido</button>
                </div>
            </div>
          )}
        </Dialog.Panel>
      </div>
    </Dialog>
  );
};

export default AddDomainModal;
