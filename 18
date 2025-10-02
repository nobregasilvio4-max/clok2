import React, { useState } from 'react';
import { NavLink } from 'react-router-dom';
import { 
  LayoutDashboard, Shield, Globe, Zap, AlertTriangle, FileText, HelpCircle,
  Users, DollarSign, BarChart3, Settings, Book, MessageSquare, Plug, LogOut, ChevronDown, Menu, X
} from 'lucide-react';
import { useAuthStore } from '../../store/authStore';
import { motion, AnimatePresence } from 'framer-motion';

const Sidebar: React.FC = () => {
  const { profile, signOut } = useAuthStore();
  const isAdmin = profile?.role === 'admin';
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);

  const adminMenuItems = [
    { path: '/', label: 'Dashboard', icon: LayoutDashboard },
    { path: '/protecoes', label: 'Proteções', icon: Shield },
    { path: '/dominios', label: 'Domínios', icon: Globe },
    { path: '/quebra-cloaker', label: 'Quebra-Cloaker', icon: Zap },
    { path: '/alertas', label: 'Alertas', icon: AlertTriangle, badge: 3 },
    { path: '/logs', label: 'Logs', icon: FileText },
    { path: '/integracoes', label: 'Integrações', icon: Plug },
    { path: '/usuarios', label: 'Usuários', icon: Users },
    { path: '/financeiro', label: 'Financeiro', icon: DollarSign },
    { path: '/analytics', label: 'Analytics', icon: BarChart3 },
    { path: '/configuracoes', label: 'Configurações', icon: Settings },
    { path: '/documentacao', label: 'Documentação', icon: Book },
    { path: '/suporte', label: 'Suporte', icon: MessageSquare },
  ];

  const clientMenuItems = [
    { path: '/', label: 'Dashboard', icon: LayoutDashboard },
    { path: '/dominios', label: 'Meus Domínios', icon: Globe },
    { path: '/protecoes', label: 'Proteções', icon: Shield },
    { path: '/analytics', label: 'Analytics', icon: BarChart3 },
    { path: '/conta', label: 'Minha Conta', icon: Settings },
    { path: '/suporte', label: 'Suporte', icon: MessageSquare },
  ];

  const menuItems = isAdmin ? adminMenuItems : clientMenuItems;

  const SidebarContent = () => (
    <>
      <div className="p-6 border-b border-slate-800">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 bg-primary-500 rounded-lg flex items-center justify-center">
            <motion.span 
              className="text-white font-bold text-lg"
              animate={{ rotate: [0, 360], scale: [1, 1.2, 1] }}
              transition={{ duration: 2, repeat: Infinity, repeatType: "reverse" }}
            >
              C
            </motion.span>
          </div>
          <span className="text-xl font-bold text-white">CloakGhost</span>
        </div>
      </div>

      <nav className="flex-1 px-4 py-6 space-y-2 overflow-y-auto">
        {menuItems.map((item) => {
          const Icon = item.icon;
          return (
            <NavLink
              key={item.path}
              to={item.path}
              end={item.path === '/'}
              onClick={() => setIsMobileMenuOpen(false)}
              className={({ isActive }) => `sidebar-item ${isActive ? 'active' : ''}`}
            >
              <Icon size={20} />
              <span className="font-medium">{item.label}</span>
              {item.badge && (
                <span className="ml-auto bg-danger-500 text-white text-xs w-5 h-5 rounded-full flex items-center justify-center">
                  {item.badge}
                </span>
              )}
            </NavLink>
          );
        })}
      </nav>

      <div className="p-4 border-t border-slate-800">
        <div className="flex items-center gap-2 text-sm">
          <div className="w-2 h-2 bg-primary-500 rounded-full animate-pulse"></div>
          <span className="text-primary-400 font-medium">Sistema Online</span>
        </div>
      </div>

      <div className="p-4 border-t border-slate-800">
        <div className="flex items-center gap-3 mb-3">
          {profile?.avatar_url && <img src={profile.avatar_url} alt={profile.full_name || ''} className="w-8 h-8 rounded-full" />}
          <div className="flex-1 min-w-0">
            <p className="text-sm font-medium text-white truncate">{profile?.full_name}</p>
            <p className="text-xs text-slate-400 truncate">{isAdmin ? 'Administrador' : 'Cliente'}</p>
          </div>
          <ChevronDown size={16} className="text-slate-400" />
        </div>
        
        <button
          onClick={signOut}
          className="w-full flex items-center gap-2 px-3 py-2 text-sm text-slate-400 hover:text-red-400 hover:bg-slate-800/50 rounded-lg transition-colors"
        >
          <LogOut size={16} />
          <span>Terminar Sessão</span>
        </button>
      </div>
    </>
  );

  return (
    <>
      {/* Mobile Header */}
      <header className="md:hidden flex items-center justify-between p-4 bg-slate-900/80 backdrop-blur-sm border-b border-slate-800 sticky top-0 z-40">
        <div className="flex items-center gap-3">
          <div className="w-8 h-8 bg-primary-500 rounded-lg flex items-center justify-center">
            <span className="text-white font-bold text-lg">C</span>
          </div>
          <span className="text-xl font-bold text-white">CloakGhost</span>
        </div>
        <button onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)} className="text-white">
          {isMobileMenuOpen ? <X size={24} /> : <Menu size={24} />}
        </button>
      </header>

      {/* Desktop Sidebar */}
      <div className="hidden md:flex flex-col w-64 bg-slate-900/50 backdrop-blur-sm border-r border-slate-800 h-screen sticky top-0">
        <SidebarContent />
      </div>
      
      {/* Mobile Sidebar */}
      <AnimatePresence>
        {isMobileMenuOpen && (
          <motion.div
            initial={{ x: '-100%' }}
            animate={{ x: 0 }}
            exit={{ x: '-100%' }}
            transition={{ type: 'spring', stiffness: 300, damping: 30 }}
            className="fixed inset-0 z-50 flex flex-col w-64 h-full bg-slate-950 border-r border-slate-800 md:hidden"
          >
            <SidebarContent />
          </motion.div>
        )}
      </AnimatePresence>
    </>
  );
};

export default Sidebar;
