import React from 'react';
import { Clock, MapPin, Shield, AlertTriangle, CheckCircle, XCircle } from 'lucide-react';
import { Activity } from '../../store/dashboardStore';
import { motion } from 'framer-motion';

interface ActivityFeedProps {
  activities: Activity[];
}

const ActivityFeed: React.FC<ActivityFeedProps> = ({ activities }) => {
  const getActivityIcon = (type: Activity['type']) => {
    switch (type) {
      case 'geo-block':
        return MapPin;
      case 'access-granted':
        return CheckCircle;
      case 'bot-blocked':
      case 'vpn-blocked':
      case 'threat-blocked':
        return XCircle;
      default:
        return Shield;
    }
  };

  const getActivityColor = (status: Activity['status']) => {
    switch (status) {
      case 'success':
        return 'text-green-400';
      case 'warning':
        return 'text-yellow-400';
      case 'error':
        return 'text-red-400';
      default:
        return 'text-slate-400';
    }
  };

  const getStatusDot = (status: Activity['status']) => {
    switch (status) {
      case 'success':
        return 'bg-green-400';
      case 'warning':
        return 'bg-yellow-400';
      case 'error':
        return 'bg-red-400';
      default:
        return 'bg-slate-400';
    }
  };

  return (
    <div className="card">
      <div className="flex items-center justify-between mb-6">
        <h3 className="text-lg font-semibold text-white">Atividade Recente</h3>
        <Clock size={20} className="text-slate-400" />
      </div>
      
      <div className="space-y-4">
        {activities.map((activity, index) => {
          const Icon = getActivityIcon(activity.type);
          
          return (
            <motion.div
              key={activity.id}
              initial={{ opacity: 0, x: -20 }}
              animate={{ opacity: 1, x: 0 }}
              transition={{ delay: index * 0.1 }}
              className="flex items-center gap-4 p-3 bg-slate-800/30 rounded-lg hover:bg-slate-800/50 transition-colors"
            >
              <div className={`p-2 rounded-lg bg-slate-800 ${getActivityColor(activity.status)}`}>
                <Icon size={16} />
              </div>
              
              <div className="flex-1 min-w-0">
                <p className="text-sm font-medium text-white truncate">
                  {activity.description}
                </p>
                <div className="flex items-center gap-2 mt-1">
                  <span className="text-xs text-slate-400">{activity.timestamp}</span>
                  {activity.ip && (
                    <>
                      <span className="text-xs text-slate-500">•</span>
                      <span className="text-xs text-slate-400">{activity.ip}</span>
                    </>
                  )}
                  {activity.country && (
                    <>
                      <span className="text-xs text-slate-500">•</span>
                      <span className="text-xs text-slate-400">{activity.country}</span>
                    </>
                  )}
                </div>
              </div>
              
              <div className={`w-2 h-2 rounded-full ${getStatusDot(activity.status)}`}></div>
            </motion.div>
          );
        })}
      </div>
      
      <button className="w-full mt-4 text-center text-sm text-primary-400 hover:text-primary-300 font-medium transition-colors">
        Ver todos os logs
      </button>
    </div>
  );
};

export default ActivityFeed;
