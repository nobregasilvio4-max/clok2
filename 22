import React from 'react';
import { Users, Shield, Globe, AlertTriangle, Clock } from 'lucide-react';
import StatsCard from './StatsCard';
import ActivityFeed from './ActivityFeed';
import SystemStatus from './SystemStatus';
import { useDashboardStore } from '../../store/dashboardStore';
import { motion } from 'framer-motion';

const DashboardView: React.FC = () => {
  const { stats, activities, systemStatus } = useDashboardStore();

  return (
    <div className="p-6 space-y-6">
      {/* Header */}
      <motion.div
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="mb-8"
      >
        <h1 className="text-3xl font-bold text-white mb-2">Dashboard</h1>
        <p className="text-slate-400">Bem-vindo ao painel de controle do CloakGhost</p>
      </motion.div>

      {/* Stats Cards */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-6">
        <StatsCard
          title="Clientes Online"
          value={stats.clientesOnline}
          icon={Users}
          color="purple"
          trend={{ value: 12, isPositive: true }}
        />
        
        <StatsCard
          title="Acessos Liberados"
          value={stats.acessosLiberados}
          icon={Shield}
          color="green"
          trend={{ value: 8, isPositive: true }}
        />
        
        <StatsCard
          title="Bots/VPNs Bloqueados"
          value={stats.botsVPNsBloqueados}
          icon={AlertTriangle}
          color="red"
          trend={{ value: 15, isPositive: true }}
        />
        
        <StatsCard
          title="Domínios Ativos"
          value={stats.dominiosAtivos}
          icon={Globe}
          color="blue"
          subtitle="← Estável"
        />
        
        <StatsCard
          title="Ameaças Bloqueadas"
          value={stats.ameacasBloqueadas}
          icon={Clock}
          color="orange"
          trend={{ value: 5, isPositive: true }}
        />
      </div>

      {/* Activity and Status */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <ActivityFeed activities={activities} />
        <SystemStatus status={systemStatus} />
      </div>

      {/* Additional Stats Row */}
      <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.3 }}
          className="card"
        >
          <h3 className="text-lg font-semibold text-white mb-4">Performance</h3>
          <div className="space-y-3">
            <div className="flex justify-between">
              <span className="text-slate-400">Total de Requests</span>
              <span className="text-white font-semibold">{stats.totalRequests.toLocaleString()}</span>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">Taxa de Bloqueio</span>
              <span className="text-red-400 font-semibold">{stats.blockedPercentage}%</span>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">Uptime</span>
              <span className="text-green-400 font-semibold">{stats.uptime}</span>
            </div>
          </div>
        </motion.div>

        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.4 }}
          className="card"
        >
          <h3 className="text-lg font-semibold text-white mb-4">Geo Analytics</h3>
          <div className="space-y-3">
            <div className="flex justify-between">
              <span className="text-slate-400">Top País</span>
              <span className="text-white font-semibold">Brasil</span>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">Bloqueios VPN</span>
              <span className="text-red-400 font-semibold">234</span>
            </div>
            <div className="flex justify-between">
              <span className="text-slate-400">Países Ativos</span>
              <span className="text-blue-400 font-semibold">47</span>
            </div>
          </div>
        </motion.div>

        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.5 }}
          className="card"
        >
          <h3 className="text-lg font-semibold text-white mb-4">Alertas Rápidos</h3>
          <div className="space-y-3">
            <div className="flex items-center gap-2">
              <div className="w-2 h-2 bg-yellow-400 rounded-full"></div>
              <span className="text-sm text-slate-300">Tráfego suspeito detectado</span>
            </div>
            <div className="flex items-center gap-2">
              <div className="w-2 h-2 bg-green-400 rounded-full"></div>
              <span className="text-sm text-slate-300">Todos os sistemas funcionais</span>
            </div>
            <div className="flex items-center gap-2">
              <div className="w-2 h-2 bg-red-400 rounded-full"></div>
              <span className="text-sm text-slate-300">API Cloudflare desconectada</span>
            </div>
          </div>
        </motion.div>
      </div>
    </div>
  );
};

export default DashboardView;
