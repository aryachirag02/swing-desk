# Backtest report

## Train window (2025-03-24 to 2026-06-03)

- **trades**: 51
- **win rate**: 45.1
- **avg win**: 15269.0
- **avg loss**: -2989.0
- **profit factor**: 4.2
- **expectancy R**: 0.593
- **avg hold days**: 29.1
- **total return pct**: 30.9
- **annualized pct**: 26.0
- **max drawdown pct**: -5.3

## Validate window (2026-06-04 to 2026-12-04)

- **trades**: 9
- **win rate**: 55.6
- **avg win**: 8911.0
- **avg loss**: -2248.0
- **profit factor**: 4.95
- **expectancy R**: 0.329
- **avg hold days**: 12.9
- **total return pct**: 6.5
- **annualized pct**: 13.4
- **max drawdown pct**: -2.0

## Tuning
- Best params on tuning window: {'buy_thr': 75, 'stop_mult': 2.0, 'trail_mult': 4.0, 'trades': 53, 'win_rate': 47.2, 'avg_win': np.float64(15640.0), 'avg_loss': np.float64(-4353.0), 'profit_factor': np.float64(3.21), 'expectancy_R': np.float64(0.903), 'avg_hold_days': np.float64(27.2), 'total_return_pct': np.float64(31.3), 'annualized_pct': np.float64(26.3), 'max_drawdown_pct': np.float64(-3.9)}
- Same params on validation: {'trades': 8, 'win_rate': 50.0, 'avg_win': np.float64(9611.0), 'avg_loss': np.float64(-5303.0), 'profit_factor': np.float64(1.81), 'expectancy_R': np.float64(0.145), 'avg_hold_days': np.float64(11.5), 'total_return_pct': np.float64(4.6), 'annualized_pct': np.float64(9.5), 'max_drawdown_pct': np.float64(-2.8)}
- Adopted: True
