import React from 'react';
import { Server, Database, Cloud, Activity } from 'lucide-react';
import { SystemStatus as SystemStatusType } from '../../store/dashboardStore';
import { motion } from 'framer-motion';

interface SystemStatusProps {
  status: SystemStatusType;
}

const SystemStatus: React.FC<SystemStatusProps> = ({ status }) => {
  const getStatusColor = (state: string) => {
    switch (state) {
      case 'online':
      case 'connected':
      case 'active':
        return 'text-green-400';
      case 'disconnected':
      case 'error':
        return 'text-red-400';
      case 'maintenance':
      case 'inactive':
        return 'text-yellow-400';
      default:
        return 'text-slate-400';
    }
  };

  const getStatusText = (state: string) => {
    switch (state) {
      case 'online':
        return 'Online';
      case 'connected':
        return 'Conectada';
      case 'disconnected':
        return 'Não Conectada';
      case 'active':
        return '24/7';
      case 'error':
        return 'Erro';
      case 'maintenance':
        return 'Manutenção';
      default:
        return 'Desconhecido';
    }
  };

  const statusItems = [
    {
      icon: Server,
      label: 'Sistema de Cloaking',
      status: status.cloaking,
    },
    {
      icon: Database,
      label: 'Base de Dados',
      status: status.database,
    },
    {
      icon: Cloud,
      label: 'API da Cloudflare',
      status: status.cloudflare,
    },
    {
      icon: Activity,
      label: 'Monitoramento',
      status: status.monitoring,
    },
  ];

  return (
    <div className="card">
      <h3 className="text-lg font-semibold text-white mb-6">Status do Sistema</h3>
      
      <div className="space-y-4">
        {statusItems.map((item, index) => {
          const Icon = item.icon;
          
          return (
            <motion.div
              key={item.label}
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: index * 0.1 }}
              className="flex items-center justify-between p-3 bg-slate-800/30 rounded-lg"
            >
              <div className="flex items-center gap-3">
                <Icon size={18} className="text-slate-400" />
                <span className="text-sm font-medium text-white">{item.label}</span>
              </div>
              
              <span className={`text-sm font-medium ${getStatusColor(item.status)}`}>
                {getStatusText(item.status)}
              </span>
            </motion.div>
          );
        })}
      </div>
    </div>
  );
};

export default SystemStatus;
