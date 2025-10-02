import React from 'react';
import { motion } from 'framer-motion';
import { User, CreditCard, Bell, Shield } from 'lucide-react';
import { useAuthStore } from '../../store/authStore';

const AccountView: React.FC = () => {
  const { profile } = useAuthStore();

  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Minha Conta</h1>
        <p className="text-slate-400">Gerencie suas informações de perfil, assinatura e faturamento.</p>
      </motion.div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {/* Profile Card */}
        <motion.div className="lg:col-span-1 card" initial={{ opacity: 0, x: -20 }} animate={{ opacity: 1, x: 0 }}>
          <div className="flex flex-col items-center text-center">
            <img src={profile?.avatar_url || ''} alt="Avatar" className="w-24 h-24 rounded-full mb-4 border-2 border-primary-500" />
            <h2 className="text-xl font-bold text-white">{profile?.full_name}</h2>
            <p className="text-slate-400">{profile?.email}</p>
            <button className="btn-secondary mt-4 text-sm">Editar Perfil</button>
          </div>
        </motion.div>

        {/* Settings Tabs */}
        <motion.div className="lg:col-span-2 card" initial={{ opacity: 0, x: 20 }} animate={{ opacity: 1, x: 0 }}>
          <div className="space-y-6">
            {/* Subscription */}
            <div>
              <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><CreditCard size={20} /> Assinatura</h3>
              <div className="p-4 bg-slate-800/50 rounded-lg">
                <div className="flex justify-between items-center">
                  <div>
                    <p className="text-slate-300">Seu plano atual</p>
                    <p className="text-xl font-bold text-primary-400">Pro</p>
                  </div>
                  <button className="btn-primary">Fazer Upgrade</button>
                </div>
                <p className="text-xs text-slate-400 mt-2">Sua assinatura será renovada em 15 de Julho de 2025.</p>
              </div>
            </div>

            {/* Notifications */}
            <div>
              <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><Bell size={20} /> Notificações</h3>
              <div className="space-y-2 text-sm">
                <label className="flex items-center gap-3 cursor-pointer">
                  <input type="checkbox" className="form-checkbox h-4 w-4 rounded bg-slate-700 border-slate-600 text-primary-600 focus:ring-primary-500" defaultChecked />
                  <span>Alertas de segurança por email</span>
                </label>
                <label className="flex items-center gap-3 cursor-pointer">
                  <input type="checkbox" className="form-checkbox h-4 w-4 rounded bg-slate-700 border-slate-600 text-primary-600 focus:ring-primary-500" />
                  <span>Relatórios semanais</span>
                </label>
              </div>
            </div>

            {/* Security */}
            <div>
              <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><Shield size={20} /> Segurança</h3>
              <div className="space-y-3">
                <button className="btn-secondary text-sm">Alterar Password</button>
                <button className="btn-secondary text-sm">Ativar 2FA</button>
              </div>
            </div>
          </div>
        </motion.div>
      </div>
    </div>
  );
};

export default AccountView;
