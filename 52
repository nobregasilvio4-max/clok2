import React from 'react';
import { motion } from 'framer-motion';
import { Zap, Target, Play, FileCode } from 'lucide-react';

const CloakerView: React.FC = () => {
  return (
    <div className="p-4 md:p-6 space-y-6">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Quebra-Cloaker</h1>
        <p className="text-slate-400">Analise e teste a eficácia de sistemas de cloaking.</p>
      </motion.div>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Input Section */}
        <motion.div className="card" initial={{ opacity: 0, x: -20 }} animate={{ opacity: 1, x: 0 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2">
            <Target size={20} /> Alvo da Análise
          </h3>
          <div className="space-y-4">
            <div>
              <label htmlFor="targetUrl" className="block text-sm font-medium text-slate-300 mb-1">URL do Alvo</label>
              <input
                id="targetUrl"
                type="url"
                className="input-field"
                placeholder="https://exemplo.com"
              />
            </div>
            <div>
              <label htmlFor="userAgent" className="block text-sm font-medium text-slate-300 mb-1">User-Agent</label>
              <select id="userAgent" className="input-field">
                <option>Googlebot (Desktop)</option>
                <option>Googlebot (Mobile)</option>
                <option>Bingbot</option>
                <option>Chrome (Windows)</option>
                <option>Safari (iPhone)</option>
              </select>
            </div>
            <div>
              <label htmlFor="proxy" className="block text-sm font-medium text-slate-300 mb-1">Proxy (Opcional)</label>
              <input
                id="proxy"
                type="text"
                className="input-field"
                placeholder="http://user:pass@host:port"
              />
            </div>
            <button className="btn-primary w-full flex items-center justify-center gap-2">
              <Play size={16} /> Iniciar Análise
            </button>
          </div>
        </motion.div>

        {/* Results Section */}
        <motion.div className="card" initial={{ opacity: 0, x: 20 }} animate={{ opacity: 1, x: 0 }}>
          <h3 className="text-lg font-semibold text-white mb-4 flex items-center gap-2">
            <FileCode size={20} /> Resultados
          </h3>
          <div className="h-96 bg-slate-950/50 rounded-lg p-4 font-mono text-sm text-slate-300 overflow-auto">
            <pre>
              <code>
                {'// Os resultados da análise aparecerão aqui...\n\n'}
                {'{\n'}
                {'  "status": "Aguardando análise",\n'}
                {'  "target_url": null,\n'}
                {'  "final_url": null,\n'}
                {'  "is_cloaked": null,\n'}
                {'  "headers": {},\n'}
                {'  "body_diff": null\n'}
                {'}'}
              </code>
            </pre>
          </div>
        </motion.div>
      </div>
    </div>
  );
};

export default CloakerView;
