import React, { useState, useEffect } from 'react';
import { motion } from 'framer-motion';
import { DollarSign, TrendingUp, TrendingDown, Users, LoaderCircle } from 'lucide-react';
import { Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, ComposedChart, Bar, Pie, Cell, PieChart } from 'recharts';
import { generateRevenueData } from '../../lib/mockData';
import Badge from '../ui/Badge';
import { format } from 'date-fns';
import { supabase } from '../../lib/supabase';

const revenueData = generateRevenueData();
const planData = [
  { name: 'Basic', value: 400 },
  { name: 'Pro', value: 300 },
  { name: 'Enterprise', value: 150 },
];
const COLORS = ['#34d399', '#60a5fa', '#a855f7'];

type TransactionView = {
  id: string;
  amount: number;
  status: string;
  created_at: string;
  profiles: {
    full_name: string | null;
  } | null;
  plans: {
    name: string;
  } | null;
};

const FinancialView: React.FC = () => {
  const [transactions, setTransactions] = useState<TransactionView[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchTransactions = async () => {
      setLoading(true);
      const { data, error } = await supabase
        .from('transactions')
        .select(`
          id,
          amount,
          status,
          created_at,
          profiles ( full_name ),
          plans ( name )
        `)
        .order('created_at', { ascending: false })
        .limit(10);

      if (error) {
        console.error("Error fetching transactions:", error);
      } else if (data) {
        setTransactions(data as unknown as TransactionView[]);
      }
      setLoading(false);
    };

    fetchTransactions();
  }, []);

  const getStatusBadge = (status: string) => {
    switch (status) {
      case 'Completed':
        return <Badge variant="success">Completo</Badge>;
      case 'Pending':
        return <Badge variant="warning">Pendente</Badge>;
      case 'Failed':
        return <Badge variant="danger">Falhou</Badge>;
      default:
        return <Badge variant="default">Desconhecido</Badge>;
    }
  };

  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Dashboard Financeiro</h1>
        <p className="text-slate-400">Resumo das métricas financeiras chave do seu SaaS.</p>
      </motion.div>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <MetricCard icon={DollarSign} title="MRR" value="$12,450" trend="+2.5%" isPositive />
        <MetricCard icon={TrendingUp} title="ARR" value="$149,400" trend="+2.5%" isPositive />
        <MetricCard icon={TrendingDown} title="Churn Rate" value="1.2%" trend="-0.3%" isPositive={false} />
        <MetricCard icon={Users} title="LTV" value="$2,340" trend="+5%" isPositive />
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div className="lg:col-span-2 card">
          <h3 className="text-lg font-semibold text-white mb-4">Receita Mensal</h3>
          <div className="h-72">
            <ResponsiveContainer>
              <ComposedChart data={revenueData}>
                <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.1)" />
                <XAxis dataKey="name" tick={{ fill: '#94a3b8' }} />
                <YAxis tick={{ fill: '#94a3b8' }} />
                <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: '1px solid #334155' }} />
                <Legend wrapperStyle={{ color: '#94a3b8' }} />
                <Bar dataKey="receita" barSize={20} fill="rgba(52, 211, 153, 0.4)" />
                <Line type="monotone" dataKey="receita" stroke="#34d399" strokeWidth={2} />
              </ComposedChart>
            </ResponsiveContainer>
          </div>
        </div>
        <div className="card">
          <h3 className="text-lg font-semibold text-white mb-4">Planos Populares</h3>
          <div className="h-72">
            <ResponsiveContainer>
              <PieChart>
                <Pie data={planData} cx="50%" cy="50%" labelLine={false} outerRadius={80} fill="#8884d8" dataKey="value" nameKey="name" label>
                  {planData.map((entry, index) => <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />)}
                </Pie>
                <Tooltip contentStyle={{ backgroundColor: '#1e293b', border: '1px solid #334155' }} />
                <Legend wrapperStyle={{ color: '#94a3b8' }} />
              </PieChart>
            </ResponsiveContainer>
          </div>
        </div>
      </div>

      <div className="card">
        <h3 className="text-lg font-semibold text-white mb-4">Transações Recentes</h3>
        {loading ? (
            <div className="flex justify-center items-center h-48">
              <LoaderCircle className="w-8 h-8 animate-spin text-primary-500" />
            </div>
          ) : (
            <>
              {/* Mobile View */}
              <div className="md:hidden space-y-4">
                {transactions.map(tx => (
                  <div key={tx.id} className="card !p-4">
                    <div className="flex justify-between items-start">
                      <div>
                        <p className="font-semibold text-white">{tx.profiles?.full_name}</p>
                        <p className="text-sm text-slate-400">{tx.plans?.name}</p>
                      </div>
                      <span className="text-lg font-bold text-green-400">${tx.amount.toFixed(2)}</span>
                    </div>
                    <div className="flex justify-between items-center mt-2 text-xs">
                      {getStatusBadge(tx.status)}
                      <span className="text-slate-500">{format(new Date(tx.created_at), 'dd/MM/yy HH:mm')}</span>
                    </div>
                  </div>
                ))}
              </div>

              {/* Desktop View */}
              <div className="hidden md:block overflow-x-auto">
                <table className="w-full text-left">
                  <thead>
                    <tr className="border-b border-slate-800">
                      <th className="p-4 text-sm font-semibold text-slate-400">Cliente</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Plano</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Valor</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Status</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Data</th>
                    </tr>
                  </thead>
                  <tbody>
                    {transactions.map(tx => (
                      <tr key={tx.id} className="border-b border-slate-800 last:border-b-0 hover:bg-slate-800/30">
                        <td className="p-4 text-white">{tx.profiles?.full_name || 'N/A'}</td>
                        <td className="p-4 text-slate-300">{tx.plans?.name || 'N/A'}</td>
                        <td className="p-4 text-green-400 font-medium">${tx.amount.toFixed(2)}</td>
                        <td className="p-4">{getStatusBadge(tx.status)}</td>
                        <td className="p-4 text-slate-400">{format(new Date(tx.created_at), 'dd/MM/yyyy HH:mm')}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </>
          )}
      </div>
    </div>
  );
};

interface MetricCardProps {
  icon: React.ElementType;
  title: string;
  value: string;
  trend: string;
  isPositive: boolean;
}

const MetricCard: React.FC<MetricCardProps> = ({ icon: Icon, title, value, trend, isPositive }) => {
  return (
    <motion.div 
      className="card"
      whileHover={{ scale: 1.05, backgroundColor: 'rgba(30, 41, 59, 0.7)' }}
    >
      <div className="flex items-center justify-between mb-2">
        <h3 className="text-slate-400 font-medium">{title}</h3>
        <Icon className="text-slate-500" size={20} />
      </div>
      <p className="text-3xl font-bold text-white mb-2">{value}</p>
      <div className={`text-sm font-medium ${isPositive ? 'text-green-400' : 'text-red-400'}`}>
        {trend} vs. mês passado
      </div>
    </motion.div>
  );
};

export default FinancialView;
