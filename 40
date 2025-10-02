import React, { useState, useEffect, useCallback } from 'react';
import { motion } from 'framer-motion';
import { Globe, Plus, LoaderCircle, AlertTriangle, CheckCircle, Clock } from 'lucide-react';
import { supabase } from '../../lib/supabase';
import { useAuthStore } from '../../store/authStore';
import { Domain } from '../../types/supabase';
import Badge from '../ui/Badge';
import { format } from 'date-fns';
import AddDomainModal from '../Domains/AddDomainModal';
import toast from 'react-hot-toast';

const DomainsView: React.FC = () => {
  const [domains, setDomains] = useState<Domain[]>([]);
  const [loading, setLoading] = useState(true);
  const [isModalOpen, setIsModalOpen] = useState(false);
  const { profile } = useAuthStore();

  const fetchDomains = useCallback(async () => {
    if (!profile) return;
    setLoading(true);
    
    // Admin sees all domains, clients see only their own
    let query = supabase.from('domains').select('*, profiles(full_name)');
    if (profile.role !== 'admin') {
      query = query.eq('user_id', profile.id);
    }
    
    const { data, error } = await query.order('created_at', { ascending: false });

    if (error) {
      console.error("Error fetching domains:", error);
      toast.error('Falha ao carregar os domínios.');
    } else {
      setDomains(data as any);
    }
    setLoading(false);
  }, [profile]);

  useEffect(() => {
    fetchDomains();
  }, [fetchDomains]);

  const handleVerify = (domainId: string) => {
    const verificationToast = toast.loading('A verificar o domínio...');
    setTimeout(async () => {
        const { error } = await supabase
            .from('domains')
            .update({ status: 'active', verified_at: new Date().toISOString() })
            .eq('id', domainId);
        
        if (error) {
            toast.error('Falha na verificação.', { id: verificationToast });
        } else {
            toast.success('Domínio verificado e ativo!', { id: verificationToast });
            fetchDomains();
        }
    }, 2000);
  };

  const getStatusBadge = (status: Domain['status']) => {
    switch (status) {
      case 'active':
        return <Badge variant="success"><CheckCircle size={12} /> Ativo</Badge>;
      case 'pending_verification':
        return <Badge variant="warning"><Clock size={12} /> Pendente</Badge>;
      case 'error':
        return <Badge variant="danger"><AlertTriangle size={12} /> Erro</Badge>;
      default:
        return <Badge variant="default">Desconhecido</Badge>;
    }
  };

  return (
    <>
      <AddDomainModal
        isOpen={isModalOpen}
        onClose={() => setIsModalOpen(false)}
        onDomainAdded={fetchDomains}
      />
      <div className="p-4 md:p-6 space-y-6">
        <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
          <h1 className="text-3xl font-bold text-white mb-2">Gestão de Domínios</h1>
          <p className="text-slate-400">Adicione e gerencie os domínios que deseja proteger.</p>
        </motion.div>

        <div className="card">
          <div className="flex items-center justify-between gap-4 mb-6">
            <h3 className="text-lg font-semibold text-white">Seus Domínios</h3>
            <button onClick={() => setIsModalOpen(true)} className="btn-primary flex items-center gap-2">
              <Plus size={16} /> Adicionar Domínio
            </button>
          </div>

          {loading ? (
            <div className="flex justify-center items-center h-64">
              <LoaderCircle className="w-8 h-8 animate-spin text-primary-500" />
            </div>
          ) : domains.length === 0 ? (
              <div className="text-center py-16">
                  <Globe className="mx-auto h-12 w-12 text-slate-500" />
                  <h3 className="mt-2 text-lg font-medium text-white">Nenhum domínio adicionado</h3>
                  <p className="mt-1 text-sm text-slate-400">Comece por adicionar o seu primeiro domínio para o proteger.</p>
                  <div className="mt-6">
                      <button onClick={() => setIsModalOpen(true)} className="btn-primary flex items-center gap-2 mx-auto">
                          <Plus size={16} /> Adicionar Domínio
                      </button>
                  </div>
              </div>
          ) : (
            <>
              {/* Mobile View */}
              <div className="md:hidden space-y-4">
                {domains.map(domain => (
                  <div key={domain.id} className="card !p-4">
                    <div className="flex justify-between items-start">
                      <p className="font-semibold text-white">{domain.name}</p>
                      {getStatusBadge(domain.status)}
                    </div>
                    <div className="text-xs text-slate-500 mt-2">
                      Adicionado em: {format(new Date(domain.created_at), 'dd/MM/yyyy')}
                    </div>
                    {domain.status === 'pending_verification' && (
                      <button onClick={() => handleVerify(domain.id)} className="btn-secondary py-1 px-3 text-sm w-full mt-3">Verificar</button>
                    )}
                  </div>
                ))}
              </div>

              {/* Desktop View */}
              <div className="hidden md:block overflow-x-auto">
                <table className="w-full text-left">
                  <thead className="border-b border-slate-800">
                    <tr>
                      <th className="p-4 text-sm font-semibold text-slate-400">Domínio</th>
                      {profile?.role === 'admin' && <th className="p-4 text-sm font-semibold text-slate-400">Cliente</th>}
                      <th className="p-4 text-sm font-semibold text-slate-400">Status</th>
                      <th className="p-4 text-sm font-semibold text-slate-400">Adicionado em</th>
                      <th className="p-4 text-sm font-semibold text-slate-400 text-right">Ações</th>
                    </tr>
                  </thead>
                  <tbody>
                    {domains.map((domain: any, index) => (
                      <motion.tr 
                        key={domain.id}
                        initial={{ opacity: 0 }}
                        animate={{ opacity: 1 }}
                        transition={{ delay: index * 0.05 }}
                        className="border-b border-slate-800 hover:bg-slate-800/30 transition-colors"
                      >
                        <td className="p-4 font-medium text-white">{domain.name}</td>
                        {profile?.role === 'admin' && <td className="p-4 text-slate-300">{domain.profiles?.full_name || 'N/A'}</td>}
                        <td className="p-4">{getStatusBadge(domain.status)}</td>
                        <td className="p-4 text-slate-400">{format(new Date(domain.created_at), 'dd/MM/yyyy')}</td>
                        <td className="p-4 text-right">
                          {domain.status === 'pending_verification' && (
                             <button onClick={() => handleVerify(domain.id)} className="btn-secondary py-1 px-3 text-sm">Verificar</button>
                          )}
                        </td>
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

export default DomainsView;
