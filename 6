import React, { useEffect } from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import { useAuthStore } from './store/authStore';
import { motion, AnimatePresence } from 'framer-motion';
import { Toaster } from 'react-hot-toast';
import { LoaderCircle } from 'lucide-react';

import Sidebar from './components/Layout/Sidebar';
import DashboardView from './components/Dashboard/DashboardView';
import ProtectionsView from './components/Views/ProtectionsView';
import UsersView from './components/Views/UsersView';
import FinancialView from './components/Views/FinancialView';
import DomainsView from './components/Views/DomainsView';
import SettingsView from './components/Views/SettingsView';
import AuthView from './views/AuthView';
import LogsView from './components/Views/LogsView';
import AlertsView from './components/Views/AlertsView';
import AnalyticsView from './components/Views/AnalyticsView';
import IntegrationsView from './components/Views/IntegrationsView';
import DocumentationView from './components/Views/DocumentationView';
import SupportView from './components/Views/SupportView';
import AccountView from './components/Views/AccountView';
import CloakerView from './components/Views/CloakerView';
import MatrixBackground from './components/Layout/MatrixBackground';

const LoadingScreen: React.FC = () => (
  <div className="min-h-screen w-screen bg-slate-950 flex flex-col items-center justify-center text-center">
    <LoaderCircle className="w-12 h-12 text-primary-500 animate-spin mb-4" />
    <p className="text-slate-400">A carregar a sua sessão...</p>
  </div>
);

interface AdminRouteProps {
  children: React.ReactElement;
}

const AdminRoute: React.FC<AdminRouteProps> = ({ children }) => {
  const { profile } = useAuthStore();
  if (profile?.role !== 'admin') {
    return <Navigate to="/" replace />;
  }
  return children;
};

const App: React.FC = () => {
  const { isAuthenticated, loading, checkUser } = useAuthStore();

  useEffect(() => {
    checkUser();
  }, [checkUser]);

  if (loading) {
    return <LoadingScreen />;
  }

  return (
    <Router>
      <Toaster
        position="bottom-right"
        toastOptions={{
          className: '',
          style: {
            margin: '1rem',
            background: '#1e293b',
            color: '#e2e8f0',
            border: '1px solid #334155',
          },
        }}
      />
      <div className="min-h-screen bg-slate-950 flex flex-col md:flex-row">
        <MatrixBackground />
        
        <AnimatePresence mode="wait">
          {!isAuthenticated ? (
            <motion.div key="login" className="w-full" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
              <AuthView />
            </motion.div>
          ) : (
            <motion.div key="app" className="flex flex-col md:flex-row w-full" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} transition={{ duration: 0.5 }}>
              <Sidebar />
              <main className="flex-1 overflow-auto relative z-10">
                <Routes>
                  <Route path="/" element={<DashboardView />} />
                  <Route path="/protecoes" element={<ProtectionsView />} />
                  <Route path="/dominios" element={<DomainsView />} />
                  <Route path="/analytics" element={<AnalyticsView />} />
                  <Route path="/suporte" element={<SupportView />} />
                  <Route path="/conta" element={<AccountView />} />
                  
                  {/* Admin-only Routes */}
                  <Route path="/usuarios" element={<AdminRoute><UsersView /></AdminRoute>} />
                  <Route path="/financeiro" element={<AdminRoute><FinancialView /></AdminRoute>} />
                  <Route path="/configuracoes" element={<AdminRoute><SettingsView /></AdminRoute>} />
                  <Route path="/quebra-cloaker" element={<AdminRoute><CloakerView /></AdminRoute>} />
                  <Route path="/alertas" element={<AdminRoute><AlertsView /></AdminRoute>} />
                  <Route path="/logs" element={<AdminRoute><LogsView /></AdminRoute>} />
                  <Route path="/integracoes" element={<AdminRoute><IntegrationsView /></AdminRoute>} />
                  <Route path="/documentacao" element={<AdminRoute><DocumentationView /></AdminRoute>} />
                  
                  {/* Redirect for help, as it's part of docs now */}
                  <Route path="/ajuda" element={<Navigate to="/documentacao" replace />} />
                </Routes>
              </main>
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </Router>
  );
};

export default App;
