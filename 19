import React from 'react';
import { LucideIcon } from 'lucide-react';
import { motion } from 'framer-motion';

interface StatsCardProps {
  title: string;
  value: string | number;
  icon: LucideIcon;
  color: 'purple' | 'green' | 'red' | 'blue' | 'orange';
  subtitle?: string;
  trend?: {
    value: number;
    isPositive: boolean;
  };
}

const colorClasses = {
  purple: 'from-purple-500 to-purple-600 glow-purple',
  green: 'from-green-500 to-green-600 glow-green',
  red: 'from-red-500 to-red-600 glow-red',
  blue: 'from-blue-500 to-blue-600 glow-blue',
  orange: 'from-orange-500 to-orange-600 glow-orange',
};

const StatsCard: React.FC<StatsCardProps> = ({ 
  title, 
  value, 
  icon: Icon, 
  color, 
  subtitle,
  trend 
}) => {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.5 }}
      className={`bg-gradient-to-br ${colorClasses[color]} p-6 rounded-xl text-white relative overflow-hidden group hover:scale-105 transition-transform duration-300`}
    >
      {/* Background Pattern */}
      <div className="absolute inset-0 opacity-10">
        <div className="matrix-bg w-full h-full"></div>
      </div>
      
      {/* Content */}
      <div className="relative z-10">
        <div className="flex items-center justify-between mb-4">
          <div className="p-2 bg-white/10 rounded-lg backdrop-blur-sm">
            <Icon size={24} />
          </div>
          {trend && (
            <div className={`text-sm font-medium ${trend.isPositive ? 'text-green-200' : 'text-red-200'}`}>
              {trend.isPositive ? '+' : ''}{trend.value}%
            </div>
          )}
        </div>
        
        <div className="space-y-1">
          <h3 className="text-white/80 text-sm font-medium">{title}</h3>
          <p className="text-3xl font-bold">{value}</p>
          {subtitle && (
            <p className="text-white/60 text-sm">{subtitle}</p>
          )}
        </div>
      </div>
      
      {/* Hover Effect */}
      <div className="absolute inset-0 bg-white/5 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
    </motion.div>
  );
};

export default StatsCard;
