import React from 'react';
import clsx from 'clsx';

interface BadgeProps {
  variant: 'success' | 'warning' | 'danger' | 'info' | 'default';
  children: React.ReactNode;
  className?: string;
}

const badgeVariants = {
  success: 'bg-green-500/10 text-green-400',
  warning: 'bg-yellow-500/10 text-yellow-400',
  danger: 'bg-red-500/10 text-red-400',
  info: 'bg-blue-500/10 text-blue-400',
  default: 'bg-slate-700/50 text-slate-300',
};

const Badge: React.FC<BadgeProps> = ({ variant, children, className }) => {
  return (
    <span
      className={clsx(
        'px-2 py-1 text-xs font-medium rounded-full inline-flex items-center gap-1',
        badgeVariants[variant],
        className
      )}
    >
      {children}
    </span>
  );
};

export default Badge;
