import React, { useState } from 'react';
import { motion } from 'framer-motion';
import { Book, Search } from 'lucide-react';
import { generateDocs } from '../../lib/mockData';
import ReactMarkdown from 'react-markdown';
import rehypeRaw from 'rehype-raw';

const { categories, articles } = generateDocs();

const DocumentationView: React.FC = () => {
  const [selectedArticle, setSelectedArticle] = useState(articles[0]);

  return (
    <div className="p-4 md:p-6 space-y-6 h-full flex flex-col">
      <motion.div initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}>
        <h1 className="text-3xl font-bold text-white mb-2">Documentação</h1>
        <p className="text-slate-400">Encontre guias, tutoriais e referências da API.</p>
      </motion.div>

      <div className="flex-grow grid grid-cols-1 lg:grid-cols-4 gap-6 min-h-0">
        {/* Sidebar */}
        <div className="lg:col-span-1 card !p-0 overflow-y-auto">
          <div className="p-4 border-b border-slate-800">
            <div className="relative">
              <Search className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400" size={18} />
              <input type="text" placeholder="Buscar na documentação..." className="input-field pl-10" />
            </div>
          </div>
          <div className="p-4">
            {categories.map(category => (
              <div key={category.id} className="mb-4">
                <h3 className="text-sm font-semibold text-slate-400 uppercase tracking-wider mb-2">{category.name}</h3>
                <div className="space-y-1">
                  {articles.filter(a => a.category_id === category.id).map(article => (
                    <button
                      key={article.id}
                      onClick={() => setSelectedArticle(article)}
                      className={`w-full text-left p-2 rounded-md text-sm transition-colors ${selectedArticle.id === article.id ? 'bg-primary-500/20 text-primary-300' : 'text-slate-300 hover:bg-slate-800'}`}
                    >
                      {article.title}
                    </button>
                  ))}
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* Content */}
        <div className="lg:col-span-3 card overflow-y-auto">
          {selectedArticle && (
            <motion.div 
              key={selectedArticle.id}
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              className="prose prose-invert prose-headings:text-white prose-a:text-primary-400 max-w-none"
            >
              <h1>{selectedArticle.title}</h1>
              <ReactMarkdown rehypePlugins={[rehypeRaw]}>{selectedArticle.content}</ReactMarkdown>
            </motion.div>
          )}
        </div>
      </div>
    </div>
  );
};

export default DocumentationView;
