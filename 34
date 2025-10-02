import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { supabase } from '../lib/supabase';
import toast from 'react-hot-toast';

const AuthView: React.FC = () => {
  const [isLogin, setIsLogin] = useState(true);
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [fullName, setFullName] = useState('');
  const [loading, setLoading] = useState(false);

  const handleLogin = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    const { error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) {
      toast.error(error.message);
    } else {
      toast.success('Login bem-sucedido!');
    }
    setLoading(false);
  };

  const handleSignUp = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    const { error } = await supabase.auth.signUp({
      email,
      password,
      options: {
        data: {
          full_name: fullName,
          avatar_url: `https://api.dicebear.com/8.x/initials/svg?seed=${fullName}`
        },
      },
    });
    if (error) {
      toast.error(error.message);
    } else {
      toast.success('Conta criada! Verifique o seu e-mail para confirmação.');
    }
    setLoading(false);
  };

  return (
    <div className="min-h-screen w-screen bg-slate-950 flex items-center justify-center p-4">
      <motion.div
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="w-full max-w-md"
      >
        <div className="text-center mb-8">
          <h1 className="text-4xl font-bold text-white">CloakGhost 2.0</h1>
          <p className="text-slate-400 mt-2">
            {isLogin ? 'Bem-vindo de volta!' : 'Crie a sua conta para começar.'}
          </p>
        </div>

        <div className="card p-8">
          <div className="flex border-b border-slate-800 mb-6">
            <button
              onClick={() => setIsLogin(true)}
              className={`flex-1 py-3 text-sm font-medium transition-colors ${isLogin ? 'text-primary-400 border-b-2 border-primary-500' : 'text-slate-400 hover:text-white'}`}
            >
              Login
            </button>
            <button
              onClick={() => setIsLogin(false)}
              className={`flex-1 py-3 text-sm font-medium transition-colors ${!isLogin ? 'text-primary-400 border-b-2 border-primary-500' : 'text-slate-400 hover:text-white'}`}
            >
              Registar
            </button>
          </div>

          <form onSubmit={isLogin ? handleLogin : handleSignUp} className="space-y-4">
            {!isLogin && (
              <div>
                <label className="text-sm font-medium text-slate-300" htmlFor="fullName">Nome Completo</label>
                <input
                  id="fullName"
                  type="text"
                  value={fullName}
                  onChange={(e) => setFullName(e.target.value)}
                  required
                  className="w-full mt-1 bg-slate-800/50 border border-slate-700 rounded-lg px-3 py-2 text-white focus:ring-2 focus:ring-primary-500 focus:outline-none transition"
                />
              </div>
            )}
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="email">Email</label>
              <input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                required
                className="w-full mt-1 bg-slate-800/50 border border-slate-700 rounded-lg px-3 py-2 text-white focus:ring-2 focus:ring-primary-500 focus:outline-none transition"
              />
            </div>
            <div>
              <label className="text-sm font-medium text-slate-300" htmlFor="password">Password</label>
              <input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
                className="w-full mt-1 bg-slate-800/50 border border-slate-700 rounded-lg px-3 py-2 text-white focus:ring-2 focus:ring-primary-500 focus:outline-none transition"
              />
            </div>

            <motion.button
              type="submit"
              disabled={loading}
              className="w-full btn-primary py-3 mt-4 disabled:bg-slate-600"
              whileHover={{ scale: loading ? 1 : 1.02 }}
              whileTap={{ scale: loading ? 1 : 0.98 }}
            >
              {loading ? 'A processar...' : (isLogin ? 'Entrar' : 'Criar Conta')}
            </motion.button>
          </form>
        </div>
      </motion.div>
    </div>
  );
};

export default AuthView;
