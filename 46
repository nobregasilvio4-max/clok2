import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { AlertTriangle, Bell, Check, Eye } from 'lucide-react';
import { generateAlerts } from '../../lib/mockData';
import Badge from '../ui/Badge';
import { formatDistanceToNow } from 'date-fns';
import { pt } from 'date-fns/locale';

const alertsData = generateAlerts(15);

const AlertsView: React.FC = () => {
  const [alerts, setAlerts] = useState(alertsData);

  const markAsRead = (id: number) => {
    setAlerts(alerts.map(alert => alert.id === id ? { ...alert, is_read: true } : alert));
  };

  const getSeverityBadge = (severity: string) => {
    switch (severity) {
      case 'critical': return <Badge variant="danger" className="!bg-red-700/50 !text-red-300">Crítico</Badge>;
      case 'high': return <Badge variant="danger">Alto</Badge>;
      case 'medium': return <Badge variant="warning">Médio</Badge>;
      case 'low': return <Badge variant="info">Baixo</Badge>;
      default: return <Badge variant="default">Info</Badge>;
    }
  };

  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Central de Alertas</h1>
        <p className="text-slate-400">Monitore eventos de segurança importantes e anomalias.</p>
      </motion.div>

      <div className="card">
        <div className="flex items-center justify-between gap-4 mb-6">
          <h3 className="text-lg font-semibold text-white">Alertas Recentes</h3>
          <button className="btn-secondary flex items-center gap-2">
            <Check size={16} /> Marcar todos como lidos
          </button>
        </div>

        <div className="space-y-3">
          {alerts.map((alert, index) => (
            <motion.div
              key={alert.id}
              initial={{ opacity: 0, x: -20 }}
              animate={{ opacity: 1, x: 0 }}
              transition={{ delay: index * 0.05 }}
              className={`flex flex-col md:flex-row items-start md:items-center gap-4 p-4 rounded-lg transition-colors ${
                alert.is_read ? 'bg-slate-800/20' : 'bg-primary-500/10'
              }`}
            >
              <div className="flex-shrink-0">
                {getSeverityBadge(alert.severity)}
              </div>
              <div className="flex-1">
                <p className={`font-medium ${alert.is_read ? 'text-slate-300' : 'text-white'}`}>{alert.type}</p>
                <p className="text-sm text-slate-400">{alert.description}</p>
              </div>
              <div className="flex-shrink-0 text-sm text-slate-500 self-start md:self-center">
                {formatDistanceToNow(new Date(alert.created_at), { addSuffix: true, locale: pt })}
              </div>
              {!alert.is_read && (
                <button 
                  onClick={() => markAsRead(alert.id)}
                  className="btn-secondary !py-1 !px-2 flex items-center gap-1 text-xs"
                >
                  <Eye size={12} /> Marcar como lido
                </button>
              )}
            </motion.div>
          ))}
        </div>
      </div>
    </div>
  );
};

export default AlertsView;
