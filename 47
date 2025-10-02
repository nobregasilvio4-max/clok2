import React from 'react';
import { motion } from 'framer-motion';
import { BarChart3, Globe, Bot, Shield } from 'lucide-react';
import { Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, ComposedChart, Bar, Pie, Cell, PieChart } from 'recharts';

const trafficData = [
  { name: 'Seg', allowed: 4000, blocked: 2400 },
  { name: 'Ter', allowed: 3000, blocked: 1398 },
  { name: 'Qua', allowed: 2000, blocked: 9800 },
  { name: 'Qui', allowed: 2780, blocked: 3908 },
  { name: 'Sex', allowed: 1890, blocked: 4800 },
  { name: 'Sáb', allowed: 2390, blocked: 3800 },
  { name: 'Dom', allowed: 3490, blocked: 4300 },
];

const threatData = [
  { name: 'Bots', value: 400 },
  { name: 'VPN/Proxy', value: 300 },
  { name: 'Scrapers', value: 300 },
  { name: 'Ataques', value: 200 },
];
const COLORS = ['#ef4444', '#f97316', '#eab308', '#8b5cf6'];

const geoData = [
  { name: 'EUA', blocked: 220 },
  { name: 'China', blocked: 180 },
  { name: 'Rússia', blocked: 150 },
  { name: 'Índia', blocked: 110 },
  { name: 'Brasil', blocked: 80 },
];

const AnalyticsView: React.FC = () => {
  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Analytics</h1>
        <p className="text-slate-400">Análise detalhada do tráfego e das ameaças bloqueadas.</p>
      </motion.div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <motion.div className="card" initial={{ opacity: 0, x: -20 }} animate={{ opacity: 1, x: 0 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><BarChart3 size={20} /> Tráfego Permitido vs. Bloqueado</h3>
          <div className="h-72">
            <ResponsiveContainer>
              <ComposedChart data={trafficData}>
                <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.1)" />
                <XAxis dataKey="name" tick={{ fill: '#94a3b8' }} />
                <YAxis tick={{ fill: '#94a3b8' }} />
                <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: '1px solid #334155' }} />
                <Legend wrapperStyle={{ color: '#94a3b8' }} />
                <Bar dataKey="blocked" name="Bloqueado" barSize={20} fill="rgba(239, 68, 68, 0.5)" />
                <Line type="monotone" dataKey="allowed" name="Permitido" stroke="#34d399" strokeWidth={2} />
              </ComposedChart>
            </ResponsiveContainer>
          </div>
        </motion.div>

        <motion.div className="card" initial={{ opacity: 0, x: 20 }} animate={{ opacity: 1, x: 0 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><Bot size={20} /> Tipos de Ameaças</h3>
          <div className="h-72">
            <ResponsiveContainer>
              <PieChart>
                <Pie data={threatData} cx="50%" cy="50%" labelLine={false} outerRadius={100} fill="#8884d8" dataKey="value" nameKey="name">
                  {threatData.map((entry, index) => <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />)}
                </Pie>
                <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: '1px solid #334155' }} />
                <Legend wrapperStyle={{ color: '#94a3b8' }} />
              </PieChart>
            </ResponsiveContainer>
          </div>
        </motion.div>
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <motion.div className="lg:col-span-2 card" initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.2 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><Globe size={20} /> Top Países Bloqueados</h3>
          <div className="h-72">
            <ResponsiveContainer>
              <ComposedChart layout="vertical" data={geoData}>
                <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.1)" />
                <XAxis type="number" tick={{ fill: '#94a3b8' }} />
                <YAxis dataKey="name" type="category" tick={{ fill: '#94a3b8' }} />
                <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: '1px solid #334155' }} />
                <Bar dataKey="blocked" name="Bloqueios" barSize={20} fill="rgba(249, 115, 22, 0.6)" />
              </ComposedChart>
            </ResponsiveContainer>
          </div>
        </motion.div>

        <motion.div className="card" initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.3 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2"><Shield size={20} /> Resumo de Proteção</h3>
          <div className="space-y-4">
            <div className="flex justify-between items-center">
              <span className="text-slate-300">Taxa de Bloqueio Geral</span>
              <span className="text-2xl font-bold text-red-400">32.7%</span>
            </div>
            <div className="flex justify-between items-center">
              <span className="text-slate-300">Total de Ameaças</span>
              <span className="text-xl font-bold text-white">1,200</span>
            </div>
            <div className="flex justify-between items-center">
              <span className="text-slate-300">Domínio mais atacado</span>
              <span className="text-sm font-medium text-slate-300 bg-slate-700 px-2 py-1 rounded">exemplo-alvo.com</span>
            </div>
            <div className="flex justify-between items-center">
              <span className="text-slate-300">Proteção mais acionada</span>
              <span className="text-sm font-medium text-slate-300 bg-slate-700 px-2 py-1 rounded">Detecção de Bots</span>
            </div>
          </div>
        </motion.div>
      </div>
    </div>
  );
};

export default AnalyticsView;
