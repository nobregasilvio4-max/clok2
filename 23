import React, { useState } from 'react';
import { Shield, ToggleLeft, Settings, Save, AlertTriangle, LoaderCircle } from 'lucide-react';
import { motion } from 'framer-motion';
import toast from 'react-hot-toast';

const ProtectionsView: React.FC = () => {
  const [protections, setProtections] = useState({
    geoBlocking: true,
    vpnDetection: true,
    botDetection: true,
    fingerprinting: true,
    rateLimiting: false,
    jsChallenge: true,
  });
  const [isSaving, setIsSaving] = useState(false);

  const protectionItems = [
    { key: 'geoBlocking', title: 'Geo-blocking', description: 'Bloqueia acessos de países específicos', risk: 'medium' },
    { key: 'vpnDetection', title: 'Detecção de VPN', description: 'Identifica e bloqueia conexões VPN/Proxy', risk: 'high' },
    { key: 'botDetection', title: 'Detecção de Bots', description: 'Analisa user-agents e comportamentos suspeitos', risk: 'high' },
    { key: 'fingerprinting', title: 'Fingerprinting', description: 'Cria impressões digitais únicas dos visitantes', risk: 'low' },
    { key: 'rateLimiting', title: 'Rate Limiting', description: 'Limita número de requests por IP', risk: 'medium' },
    { key: 'jsChallenge', title: 'JavaScript Challenge', description: 'Exige execução de JavaScript para validação', risk: 'low' },
  ];

  const getRiskColor = (risk: string) => {
    switch (risk) {
      case 'high': return 'text-red-400 bg-red-400/10';
      case 'medium': return 'text-yellow-400 bg-yellow-400/10';
      case 'low': return 'text-green-400 bg-green-400/10';
      default: return 'text-slate-400 bg-slate-400/10';
    }
  };

  const toggleProtection = (key: string) => {
    setProtections(prev => ({ ...prev, [key]: !prev[key as keyof typeof prev] }));
  };

  const handleSave = () => {
    setIsSaving(true);
    toast.loading('Salvando configurações...', { id: 'save-protections' });
    setTimeout(() => {
      setIsSaving(false);
      toast.success('Configurações de proteção salvas com sucesso!', { id: 'save-protections' });
    }, 1500);
  };

  return (
    <div className="p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }} className="mb-8">
        <h1 className="text-3xl font-bold text-white mb-2">Proteções</h1>
        <p className="text-slate-400">Configure as proteções ativas do seu sistema</p>
      </motion.div>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
        <motion.button initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.1 }} className="card hover:bg-slate-800/70 cursor-pointer text-left">
          <div className="flex items-center gap-3"><div className="p-2 bg-green-500/20 rounded-lg"><Shield className="text-green-400" size={20} /></div><div><h3 className="font-semibold text-white">Modo Paranoid</h3><p className="text-sm text-slate-400">Proteção máxima</p></div></div>
        </motion.button>
        <motion.button initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.2 }} className="card hover:bg-slate-800/70 cursor-pointer text-left">
          <div className="flex items-center gap-3"><div className="p-2 bg-yellow-500/20 rounded-lg"><Settings className="text-yellow-400" size={20} /></div><div><h3 className="font-semibold text-white">Modo Balanced</h3><p className="text-sm text-slate-400">Proteção equilibrada</p></div></div>
        </motion.button>
        <motion.button initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.3 }} className="card hover:bg-slate-800/70 cursor-pointer text-left">
          <div className="flex items-center gap-3"><div className="p-2 bg-blue-500/20 rounded-lg"><ToggleLeft className="text-blue-400" size={20} /></div><div><h3 className="font-semibold text-white">Modo Permissive</h3><p className="text-sm text-slate-400">Proteção leve</p></div></div>
        </motion.button>
      </div>

      <div className="card">
        <div className="flex items-center justify-between mb-6">
          <h3 className="text-lg font-semibold text-white">Configurações de Proteção</h3>
          <motion.button onClick={handleSave} disabled={isSaving} whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.95 }} className="btn-primary flex items-center gap-2 min-w-[120px] justify-center">
            {isSaving ? <LoaderCircle size={16} className="animate-spin" /> : <Save size={16} />}
            {isSaving ? 'Salvando...' : 'Salvar'}
          </motion.button>
        </div>

        <div className="space-y-4">
          {protectionItems.map((item, index) => (
            <motion.div key={item.key} initial={{ opacity: 0, x: -20 }} animate={{ opacity: 1, x: 0 }} transition={{ delay: index * 0.1 }} className="flex items-center justify-between p-4 bg-slate-800/30 rounded-lg hover:bg-slate-800/50 transition-colors">
              <div className="flex items-center gap-4">
                <button onClick={() => toggleProtection(item.key)} className={`relative w-12 h-6 rounded-full transition-colors ${protections[item.key as keyof typeof protections] ? 'bg-primary-600' : 'bg-slate-600'}`}>
                  <div className={`absolute top-1 w-4 h-4 bg-white rounded-full transition-transform ${protections[item.key as keyof typeof protections] ? 'translate-x-7' : 'translate-x-1'}`} />
                </button>
                <div><h4 className="font-medium text-white">{item.title}</h4><p className="text-sm text-slate-400">{item.description}</p></div>
              </div>
              <div className="flex items-center gap-3">
                <span className={`px-2 py-1 rounded text-xs font-medium ${getRiskColor(item.risk)}`}>
                  {item.risk === 'high' && 'Alto Risco'}
                  {item.risk === 'medium' && 'Médio Risco'}
                  {item.risk === 'low' && 'Baixo Risco'}
                </span>
                <button className="text-slate-400 hover:text-white transition-colors"><Settings size={16} /></button>
              </div>
            </motion.div>
          ))}
        </div>
      </div>

      <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.5 }} className="card border-yellow-500/20">
        <div className="flex items-start gap-3">
          <AlertTriangle className="text-yellow-400 mt-1" size={20} />
          <div>
            <h4 className="font-medium text-white mb-2">Atenção</h4>
            <p className="text-sm text-slate-400">Proteções muito agressivas podem bloquear visitantes legítimos. Teste sempre em modo sandbox antes de aplicar em produção.</p>
          </div>
        </div>
      </motion.div>
    </div>
  );
};

export default ProtectionsView;
