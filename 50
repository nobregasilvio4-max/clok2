import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { MessageSquare, Plus } from 'lucide-react';
import { generateSupportTickets } from '../../lib/mockData';
import Badge from '../ui/Badge';
import { format } from 'date-fns';

const ticketsData = generateSupportTickets(10);

const SupportView: React.FC = () => {

  const getStatusBadge = (status: string) => {
    switch (status) {
      case 'Open': return <Badge variant="success">Aberto</Badge>;
      case 'In Progress': return <Badge variant="info">Em Progresso</Badge>;
      case 'Closed': return <Badge variant="default">Fechado</Badge>;
      default: return <Badge variant="default">{status}</Badge>;
    }
  };

  const getPriorityBadge = (priority: string) => {
    switch (priority) {
      case 'High': return <Badge variant="danger">Alta</Badge>;
      case 'Medium': return <Badge variant="warning">Média</Badge>;
      case 'Low': return <Badge variant="info">Baixa</Badge>;
      default: return <Badge variant="default">{priority}</Badge>;
    }
  };

  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Suporte</h1>
        <p className="text-slate-400">Gerencie seus tickets de suporte ou abra um novo.</p>
      </motion.div>

      <div className="card">
        <div className="flex items-center justify-between gap-4 mb-6">
          <h3 className="text-lg font-semibold text-white">Seus Tickets</h3>
          <button className="btn-primary flex items-center gap-2"><Plus size={16} /> Abrir Novo Ticket</button>
        </div>

        {/* Mobile View */}
        <div className="md:hidden space-y-4">
          {ticketsData.map(ticket => (
            <div key={ticket.id} className="card !p-4">
              <div className="flex justify-between items-start mb-2">
                <span className="font-semibold text-white">{ticket.subject}</span>
                {getPriorityBadge(ticket.priority)}
              </div>
              <p className="text-sm text-slate-400 mb-3 line-clamp-2">{ticket.description}</p>
              <div className="flex justify-between items-center text-xs text-slate-400">
                {getStatusBadge(ticket.status)}
                <span>{format(new Date(ticket.created_at), 'dd/MM/yyyy')}</span>
              </div>
            </div>
          ))}
        </div>

        {/* Desktop View */}
        <div className="hidden md:block overflow-x-auto">
          <table className="w-full text-left">
            <thead className="border-b border-slate-800">
              <tr>
                <th className="p-4 text-sm font-semibold text-slate-400">Assunto</th>
                <th className="p-4 text-sm font-semibold text-slate-400">Status</th>
                <th className="p-4 text-sm font-semibold text-slate-400">Prioridade</th>
                <th className="p-4 text-sm font-semibold text-slate-400">Última Atualização</th>
              </tr>
            </thead>
            <tbody>
              {ticketsData.map((ticket, index) => (
                <motion.tr
                  key={ticket.id}
                  initial={{ opacity: 0 }}
                  animate={{ opacity: 1 }}
                  transition={{ delay: index * 0.02 }}
                  className="border-b border-slate-800 hover:bg-slate-800/30 cursor-pointer transition-colors"
                >
                  <td className="p-4 font-medium text-white">{ticket.subject}</td>
                  <td className="p-4">{getStatusBadge(ticket.status)}</td>
                  <td className="p-4">{getPriorityBadge(ticket.priority)}</td>
                  <td className="p-4 text-slate-400">{format(new Date(ticket.created_at), 'dd/MM/yyyy HH:mm')}</td>
                </motion.tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  );
};

export default SupportView;
