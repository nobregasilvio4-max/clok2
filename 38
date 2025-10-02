import React, { useState, useEffect } from 'react';
import { motion } from 'framer-motion';
import { Settings, Save, LoaderCircle, Cloud, CreditCard, Eye, EyeOff } from 'lucide-react';
import { supabase } from '../../lib/supabase';
import toast from 'react-hot-toast';

type SettingsMap = {
  [key: string]: string;
};

const SettingsView: React.FC = () => {
  const [settings, setSettings] = useState<SettingsMap>({});
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);
  const [visibleKeys, setVisibleKeys] = useState<string[]>([]);

  useEffect(() => {
    const fetchSettings = async () => {
      setLoading(true);
      const { data, error } = await supabase.from('settings').select('key, value');
      if (error) {
        toast.error('Falha ao carregar as configurações.');
        console.error(error);
      } else {
        const settingsMap = data.reduce((acc, setting) => {
          acc[setting.key] = setting.value || '';
          return acc;
        }, {} as SettingsMap);
        setSettings(settingsMap);
      }
      setLoading(false);
    };
    fetchSettings();
  }, []);

  const handleInputChange = (key: string, value: string) => {
    setSettings(prev => ({ ...prev, [key]: value }));
  };

  const handleSave = async () => {
    setSaving(true);
    const settingsToUpsert = Object.entries(settings).map(([key, value]) => ({
      key,
      value,
    }));

    const { error } = await supabase.from('settings').upsert(settingsToUpsert, { onConflict: 'key' });

    if (error) {
      toast.error('Falha ao salvar as configurações.');
      console.error(error);
    } else {
      toast.success('Configurações salvas com sucesso!');
    }
    setSaving(false);
  };
  
  const toggleVisibility = (key: string) => {
    setVisibleKeys(prev => 
      prev.includes(key) ? prev.filter(k => k !== key) : [...prev, key]
    );
  };

  const renderSettingInput = (key: string, label: string) => {
    const isVisible = visibleKeys.includes(key);
    return (
      <div>
        <label htmlFor={key} className="block text-sm font-medium text-slate-300 mb-1">{label}</label>
        <div className="relative">
          <input
            id={key}
            type={isVisible ? 'text' : 'password'}
            value={settings[key] || ''}
            onChange={(e) => handleInputChange(key, e.target.value)}
            className="input-field pr-10"
            placeholder={`Insira a sua ${label}`}
          />
          <button
            type="button"
            onClick={() => toggleVisibility(key)}
            className="absolute inset-y-0 right-0 flex items-center px-3 text-slate-400 hover:text-white"
          >
            {isVisible ? <EyeOff size={16} /> : <Eye size={16} />}
          </button>
        </div>
      </div>
    );
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center h-full">
        <LoaderCircle className="w-12 h-12 animate-spin text-primary-500" />
      </div>
    );
  }

  return (
    <div className="p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Configurações</h1>
        <p className="text-slate-400">Gerencie as integrações e chaves de API da sua plataforma.</p>
      </motion.div>

      <div className="max-w-3xl mx-auto space-y-8">
        {/* Cloudflare Settings */}
        <motion.div
          initial={{ opacity: 0, x: -20 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ delay: 0.1 }}
          className="card"
        >
          <div className="flex items-center gap-3 mb-6">
            <Cloud className="text-primary-400" size={20} />
            <h3 className="text-lg font-semibold text-white">Integrações Principais</h3>
          </div>
          <div className="space-y-4">
            {renderSettingInput('CLOUDFLARE_API_KEY', 'Chave de API da Cloudflare')}
            {renderSettingInput('CLOUDFLARE_ACCOUNT_ID', 'ID da Conta Cloudflare')}
            {renderSettingInput('CLOUDFLARE_EMAIL', 'Email da Conta Cloudflare')}
          </div>
        </motion.div>

        {/* Payment Gateway Settings */}
        <motion.div
          initial={{ opacity: 0, x: -20 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ delay: 0.2 }}
          className="card"
        >
          <div className="flex items-center gap-3 mb-6">
            <CreditCard className="text-green-400" size={20} />
            <h3 className="text-lg font-semibold text-white">Gateways de Pagamento</h3>
          </div>
          <div className="space-y-4">
            {renderSettingInput('PAYMENT_GATEWAY_API_KEY', 'Chave de API (Appmax, Paggx, etc.)')}
            {renderSettingInput('PAYMENT_GATEWAY_SECRET', 'Segredo da API (se aplicável)')}
          </div>
          <p className="text-xs text-slate-500 mt-4">
            Insira as credenciais do seu gateway de pagamento principal. A lógica de integração será adaptada conforme o provedor.
          </p>
        </motion.div>

        {/* Save Button */}
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.3 }}
          className="flex justify-end"
        >
          <button
            onClick={handleSave}
            disabled={saving}
            className="btn-primary flex items-center gap-2 min-w-[140px] justify-center"
          >
            {saving ? (
              <>
                <LoaderCircle size={16} className="animate-spin" />
                Salvando...
              </>
            ) : (
              <>
                <Save size={16} />
                Salvar Alterações
              </>
            )}
          </button>
        </motion.div>
      </div>
    </div>
  );
};

export default SettingsView;
