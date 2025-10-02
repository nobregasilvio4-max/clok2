import React, { useState, useEffect, useCallback } from 'react';
import { motion } from 'framer-motion';
import { Search, Plus, Download, LoaderCircle } from 'lucide-react';
import { supabase } from '../../lib/supabase';
import Badge from '../ui/Badge';
import { format } from 'date-fns';
import NewClientModal from '../Users/NewClientModal';

// Define a more detailed client type for the view
type ClientView = {
  id: string;
  full_name: string | null;
  email: string | null;
  avatar_url: string | null;
  created_at: string;
  plans: {
    name: string;
  } | null;
};

const UsersView: React.FC = () => {
  const [clients, setClients] = useState<ClientView[]>([]);
  const [loading, setLoading] = useState(true);
  const [isModalOpen, setIsModalOpen] = useState(false);

  const fetchClients = useCallback(async () => {
    setLoading(true);
    const { data, error } = await supabase
      .from('profiles')
      .select(`
        id,
        full_name,
        email,
        avatar_url,
        created_at,
        plans ( name )
      `)
      .order('created_at', { ascending: false });

    if (error) {
      console.error("Error fetching clients:", error);
    } else if (data) {
      setClients(data as unknown as ClientView[]);
    }
    setLoading(false);
  }, []);

  useEffect(() => {
    fetchClients();
  }, [fetchClients]);

  const getPlanBadge = (planName: string | null | undefined) => {
    if (!planName) return <Badge variant="default">Sem Plano</Badge>;
    switch (planName) {
      case 'Pro':
        return <Badge variant="info">Pro</Badge>;
      case 'Enterprise':
        return <Badge variant="default" className="!bg-purple-500/10 !text-purple-400">Enterprise</Badge>;
      default:
        return <Badge variant="default">{planName}</Badge>;
    }
  };

  return (
    <>
      <NewClientModal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        onClientAdded={fetchClients}
      />
      <div className="p-4 md:p-6 space-y-6">
        <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
          <h1 className="text-3xl font-bold text-white mb-2">Gestão de Usuários</h1>
          <p className="text-slate-400">Visualize e gerencie todos os clientes da plataforma.</p>
        </motion.div>

        <div className="card">
          <div className="flex flex-col md:flex-row items-center justify-between gap-4 mb-6">
            <div className="relative w-full md:max-w-xs">
              <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" size={18} />
              <input type="text" placeholder="Buscar cliente..." className="input-field pl-10" />
            </div>
            <div className="flex items-center gap-2">
              <button className="btn-secondary flex items-center gap-2"><Download size={16} /> Exportar</button>
              <button onClick={() => setIsModalOpen(true)} className="btn-primary flex items-center gap-2"><Plus size={16} /> Novo Cliente</button>
            </div>
          </div>

          {loading ? (
            <div className="flex justify-center items-center h-64">
              <LoaderCircle className="w-8 h-8 animate-spin text-primary-500" />
            </div>
          ) : (
            <>
              {/* Mobile View */}
              <div className="md:hidden space-y-4">
                {clients.map(client => (
                  <div key={client.id} className="card !p-4">
                    <div className="flex items-center gap-3 mb-3">
                      <img src={client.avatar_url || ''} alt={client.full_name || ''} className="w-10 h-10 rounded-full bg-slate-700" />
                      <div>
                        <p className="font-semibold text-white">{client.full_name}</p>
                        <p className="text-sm text-slate-400">{client.email}</p>
                      </div>
                    </div>
                    <div className="flex justify-between items-center text-sm">
                      <div>
                        <span className="text-slate-400">Plano: </span>
                        {getPlanBadge(client.plans?.name)}
                      </div>
                      <Badge variant="success">Ativo</Badge>
                    </div>
                    <div className="text-xs text-slate-500 mt-2">
                      Registrado em: {format(new Date(client.created_at), 'dd/MM/yyyy')}
                    </div>
                  </div>
                ))}
              </div>

              {/* Desktop View */}
              <div className="hidden md:block overflow-x-auto">
                <table className="w-full text-left">
                  <thead className="border-b border-slate-800">
                    <tr>
                      <th className="p-4 text-sm font-semibold text-slate-400">Nome</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Plano</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Status</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Data de Cadastro</th>
                    </tr>
                  </thead>
                  <tbody>
                    {clients.map((client, index) => (
                      <motion.tr 
                        key={client.id}
                        initial={{ opacity: 0 }}
                        animate={{ opacity: 1 }}
                        transition={{ delay: index * 0.02 }}
                        className="border-b border-slate-800 hover:bg-slate-800/30 transition-colors"
                      >
                        <td className="p-4">
                          <div className="flex items-center gap-3">
                            <img src={client.avatar_url || ''} alt={client.full_name || ''} className="w-8 h-8 rounded-full bg-slate-700" />
                            <div>
                              <p className="font-medium text-white">{client.full_name}</p>
                              <p className="text-sm text-slate-400">{client.email}</p>
                            </div>
                          </div>
                        </td>
                        <td className="p-4">{getPlanBadge(client.plans?.name)}</td>
                        <td className="p-4">
                          <Badge variant="success"><div className="w-1.5 h-1.5 bg-green-400 rounded-full"></div>Ativo</Badge>
                        </td>
                        <td className="p-4 text-slate-400">{format(new Date(client.created_at), 'dd/MM/yyyy')}</td>
                      </motion.tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </>
          )}
        </div>
      </div>
    </>
  );
};

export default UsersView;
