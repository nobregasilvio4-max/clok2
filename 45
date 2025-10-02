import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { FileText, Search, Filter, Download, CheckCircle, XCircle, MapPin } from 'lucide-react';
import { generateLogs } from '../../lib/mockData';
import Badge from '../ui/Badge';
import { format } from 'date-fns';

const logsData = generateLogs(50);

const LogsView: React.FC = () => {
  const [searchTerm, setSearchTerm] = useState('');

  const filteredLogs = logsData.filter(log =>
    log.description?.toLowerCase().includes(searchTerm.toLowerCase()) ||
    log.ip_address?.includes(searchTerm)
  );

  const getLogIcon = (type: string) => {
    switch (type) {
      case 'access-granted': return <CheckCircle className="text-green-400" size={16} />;
      case 'bot-blocked':
      case 'vpn-blocked':
      case 'threat-blocked': return <XCircle className="text-red-400" size={16} />;
      case 'geo-block': return <MapPin className="text-yellow-400" size={16} />;
      default: return <FileText className="text-slate-400" size={16} />;
    }
  };

  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Logs de Atividade</h1>
        <p className="text-slate-400">Explore todos os eventos e atividades registrados na plataforma.</p>
      </motion.div>

      <div className="card">
        <div className="flex flex-col md:flex-row items-center justify-between gap-4 mb-6">
          <div className="relative w-full md:max-w-xs">
            <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" size={18} />
            <input
              type="text"
              placeholder="Buscar nos logs..."
              value={searchTerm}
              onChange={(e) => setSearchTerm(e.target.value)}
              className="input-field pl-10"
            />
          </div>
          <div className="flex items-center gap-2">
            <button className="btn-secondary flex items-center gap-2"><Filter size={16} /> Filtrar</button>
            <button className="btn-secondary flex items-center gap-2"><Download size={16} /> Exportar</button>
          </div>
        </div>

        {/* Mobile View */}
        <div className="md:hidden space-y-4">
          {filteredLogs.map(log => (
            <div key={log.id} className="card !p-4">
              <div className="flex items-center gap-3 mb-2">
                {getLogIcon(log.type)}
                <span className="font-semibold text-white capitalize">{log.type.replace('-', ' ')}</span>
              </div>
              <p className="text-sm text-slate-300 mb-3">{log.description}</p>
              <div className="text-xs text-slate-400 space-y-1">
                <p><strong>IP:</strong> {log.ip_address} ({log.country_code})</p>
                <p><strong>Data:</strong> {format(new Date(log.created_at), 'dd/MM/yyyy HH:mm:ss')}</p>
              </div>
            </div>
          ))}
        </div>

        {/* Desktop View */}
        <div className="hidden md:block overflow-x-auto">
          <table className="w-full text-left">
            <thead className="border-b border-slate-800">
              <tr>
                <th className="p-4 text-sm font-semibold text-slate-400">Tipo</th>
                <th className="p-4 text-sm font-semibold text-slate-400">Descrição</th>
                <th className="p-4 text-sm font-semibold text-slate-400">IP</th>
                <th className="p-4 text-sm font-semibold text-slate-400">Data</th>
              </tr>
            </thead>
            <tbody>
              {filteredLogs.map((log, index) => (
                <motion.tr
                  key={log.id}
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  transition={{ delay: index * 0.02 }}
                  className="border-b border-slate-800 hover:bg-slate-800/30 transition-colors"
                >
                  <td className="p-4">
                    <div className="flex items-center gap-2">
                      {getLogIcon(log.type)}
                      <span className="text-white capitalize">{log.type.replace('-', ' ')}</span>
                    </div>
                  </td>
                  <td className="p-4 text-slate-300">{log.description}</td>
                  <td className="p-4 text-slate-400">{log.ip_address} ({log.country_code})</td>
                  <td className="p-4 text-slate-400">{format(new Date(log.created_at), 'dd/MM/yyyy HH:mm')}</td>
                </motion.tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
};

export default LogsView;
