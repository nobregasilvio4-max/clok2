import React, { useMemo } from 'react';

const MatrixBackground: React.FC = () => {
  const streams = useMemo(() => {
    const streamCount = 50;
    const chars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789<>*#&@';
    const skulls = '💀';

    return Array.from({ length: streamCount }).map((_, i) => {
      const speed = Math.random() * 8 + 4; // duration between 4 and 12 seconds
      const delay = Math.random() * -10; // start at different times
      const left = `${Math.random() * 100}vw`;
      const length = Math.floor(Math.random() * 20) + 10;
      
      let content = '';
      for (let j = 0; j < length; j++) {
        if (Math.random() > 0.95) { // 5% chance of a skull
          content += skulls;
        } else {
          content += chars[Math.floor(Math.random() * chars.length)];
        }
      }

      return (
        <span
          key={i}
          style={{
            left,
            animationDuration: `${speed}s`,
            animationDelay: `${delay}s`,
            fontSize: `${Math.random() * 0.5 + 0.75}em`, // font size between 0.75em and 1.25em
            opacity: Math.random() * 0.3 + 0.2, // opacity between 0.2 and 0.5
          }}
        >
          {content}
        </span>
      );
    });
  }, []);

  return (
    <div className="fixed inset-0 matrix-skull-bg pointer-events-none z-0">
      <div className="matrix-stream">{streams}</div>
    </div>
  );
};

export default MatrixBackground;
