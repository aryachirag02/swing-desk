# Backtest report

## Train window (2025-03-24 to 2026-06-03)

- **trades**: 51
- **win rate**: 43.1
- **avg win**: 16084.0
- **avg loss**: -2684.0
- **profit factor**: 4.55
- **expectancy R**: 0.536
- **avg hold days**: 29.0
- **total return pct**: 31.7
- **annualized pct**: 26.6
- **max drawdown pct**: -5.3

## Validate window (2026-06-04 to 2026-12-07)

- **trades**: 9
- **win rate**: 55.6
- **avg win**: 7955.0
- **avg loss**: -2772.0
- **profit factor**: 3.59
- **expectancy R**: 0.262
- **avg hold days**: 13.9
- **total return pct**: 5.8
- **annualized pct**: 11.8
- **max drawdown pct**: -2.0

## Tuning
- Best params on tuning window: {'buy_thr': 80, 'stop_mult': 2.5, 'trail_mult': 3.5, 'trades': 49, 'win_rate': 53.1, 'avg_win': np.float64(15106.0), 'avg_loss': np.float64(-4472.0), 'profit_factor': np.float64(3.82), 'expectancy_R': np.float64(0.843), 'avg_hold_days': np.float64(29.3), 'total_return_pct': np.float64(33.3), 'annualized_pct': np.float64(27.9), 'max_drawdown_pct': np.float64(-6.3)}
- Same params on validation: {'trades': 12, 'win_rate': 33.3, 'avg_win': np.float64(5747.0), 'avg_loss': np.float64(-3149.0), 'profit_factor': np.float64(0.91), 'expectancy_R': np.float64(-0.206), 'avg_hold_days': np.float64(10.5), 'total_return_pct': np.float64(2.7), 'annualized_pct': np.float64(5.5), 'max_drawdown_pct': np.float64(-3.2)}
- Adopted: False
