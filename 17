import { create } from 'zustand';

export interface DashboardStats {
  clientesOnline: number;
  acessosLiberados: number;
  botsVPNsBloqueados: number;
  dominiosAtivos: number;
  ameacasBloqueadas: number;
  uptime: string;
  totalRequests: number;
  blockedPercentage: number;
}

export interface Activity {
  id: string;
  type: 'geo-block' | 'access-granted' | 'bot-blocked' | 'vpn-blocked' | 'threat-blocked';
  description: string;
  timestamp: string;
  ip?: string;
  country?: string;
  status: 'success' | 'warning' | 'error';
}

export interface SystemStatus {
  cloaking: 'online' | 'offline' | 'maintenance';
  database: 'connected' | 'disconnected' | 'error';
  cloudflare: 'connected' | 'disconnected' | 'error';
  monitoring: 'active' | 'inactive';
}

interface DashboardState {
  stats: DashboardStats;
  activities: Activity[];
  systemStatus: SystemStatus;
  isLoading: boolean;
  updateStats: (stats: Partial<DashboardStats>) => void;
  addActivity: (activity: Omit<Activity, 'id'>) => void;
  updateSystemStatus: (status: Partial<SystemStatus>) => void;
  setLoading: (loading: boolean) => void;
}

const generateMockActivities = (): Activity[] => [
  {
    id: '1',
    type: 'geo-block',
    description: 'Geo-blocking ativado',
    timestamp: '11:00',
    ip: '192.168.1.1',
    country: 'BR',
    status: 'warning'
  },
  {
    id: '2',
    type: 'access-granted',
    description: 'Acesso permitido',
    timestamp: '10:58',
    ip: '10.0.0.1',
    country: 'PT',
    status: 'success'
  },
  {
    id: '3',
    type: 'bot-blocked',
    description: 'Bot bloqueado - User-Agent suspeito',
    timestamp: '10:55',
    ip: '203.0.113.1',
    country: 'US',
    status: 'error'
  },
  {
    id: '4',
    type: 'vpn-blocked',
    description: 'VPN detectada e bloqueada',
    timestamp: '10:52',
    ip: '198.51.100.1',
    country: 'NL',
    status: 'error'
  }
];

export const useDashboardStore = create<DashboardState>((set) => ({
  stats: {
    clientesOnline: 1,
    acessosLiberados: 1,
    botsVPNsBloqueados: 1,
    dominiosAtivos: 1,
    ameacasBloqueadas: 1,
    uptime: '99.9%',
    totalRequests: 1247,
    blockedPercentage: 23.5
  },
  activities: generateMockActivities(),
  systemStatus: {
    cloaking: 'online',
    database: 'connected',
    cloudflare: 'disconnected',
    monitoring: 'active'
  },
  isLoading: false,
  updateStats: (newStats) => set((state) => ({
    stats: { ...state.stats, ...newStats }
  })),
  addActivity: (activity) => set((state) => ({
    activities: [{ ...activity, id: Date.now().toString() }, ...state.activities.slice(0, 9)]
  })),
  updateSystemStatus: (status) => set((state) => ({
    systemStatus: { ...state.systemStatus, ...status }
  })),
  setLoading: (isLoading) => set({ isLoading }),
}));
