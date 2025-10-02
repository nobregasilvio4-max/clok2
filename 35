import React, { useState, useEffect } from 'react';
import { Dialog } from '@headlessui/react';
import { motion } from 'framer-motion';
import { supabase } from '../../lib/supabase';
import { Plan } from '../../types/supabase';
import toast from 'react-hot-toast';

interface NewClientModalProps {
  isOpen: boolean;
  onClose: () => void;
  onClientAdded: () => void;
}

const NewClientModal: React.FC<NewClientModalProps> = ({ isOpen, onClose, onClientAdded }) => {
  const [fullName, setFullName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [planId, setPlanId] = useState('');
  const [plans, setPlans] = useState<Plan[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const fetchPlans = async () => {
      const { data, error } = await supabase.from('plans').select('*');
      if (data) {
        setPlans(data);
        if (data.length > 0) {
          setPlanId(data[0].id);
        }
      }
    };
    if (isOpen) {
      fetchPlans();
    }
  }, [isOpen]);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    const { data: { user }, error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        data: {
          full_name: fullName,
          plan_id: planId,
          avatar_url: `https://api.dicebear.com/8.x/initials/svg?seed=${fullName}`
        },
      },
    });

    if (error) {
      toast.error(error.message);
    } else if (user) {
      // The trigger will handle profile creation, but we might need to update the plan_id separately
      // if the trigger doesn't handle it. Let's assume the trigger handles it for now.
      // A better trigger would also take plan_id from options.data. Let's update the user meta.
      const { error: updateError } = await supabase
        .from('profiles')
        .update({ plan_id: planId })
        .eq('id', user.id);
      
      if (updateError) {
        toast.error(`Utilizador criado, mas falha ao definir o plano: ${updateError.message}`);
      } else {
        toast.success('Novo cliente adicionado com sucesso!');
        onClientAdded();
        onClose();
      }
    }
    setLoading(false);
  };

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
          <Dialog.Title className="text-lg font-bold text-white p-6 border-b border-slate-800">
            Adicionar Novo Cliente
          </Dialog.Title>
          <form onSubmit={handleSubmit} className="p-6 space-y-4">
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="fullName">Nome Completo</label>
              <input id="fullName" type="text" value={fullName} onChange={(e) => setFullName(e.target.value)} required className="input-field" />
            </div>
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="email">Email</label>
              <input id="email" type="email" value={email} onChange={(e) => setEmail(e.target.value)} required className="input-field" />
            </div>
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="password">Password</label>
              <input id="password" type="password" value={password} onChange={(e) => setPassword(e.target.value)} required className="input-field" />
            </div>
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="plan">Plano</label>
              <select id="plan" value={planId} onChange={(e) => setPlanId(e.target.value)} required className="input-field">
                {plans.map(plan => (
                  <option key={plan.id} value={plan.id}>{plan.name} - ${plan.price}/mês</option>
                ))}
              </select>
            </div>
            <div className="flex justify-end gap-4 pt-4">
              <button type="button" onClick={onClose} className="btn-secondary">Cancelar</button>
              <button type="submit" disabled={loading} className="btn-primary disabled:bg-slate-600">
                {loading ? 'A Adicionar...' : 'Adicionar Cliente'}
              </button>
            </div>
          </form>
        </Dialog.Panel>
      </div>
    </Dialog>
  );
};

export default NewClientModal;
