I'll help design a comprehensive position sizing approach that integrates well with your existing code. Let's break this down into logical components:



Here's the logical approach for the PositionSizer class:

1. Class Structure:
```python
class PositionSizer:
    def __init__(self, 
                 base_kelly_fraction=0.5,  # Conservative Kelly
                 max_position_size=0.2,    # Max 20% of portfolio
                 min_position_size=0.01,   # Min 1% of portfolio
                 transaction_cost=0.0003,  # 0.03%
                 volatility_scaling=True,
                 session_cutoff_time="15:15:00"):  # For intraday risk management
```

2. Core Components:

a) Risk Assessment Pipeline:
- Calculate position-level risk metrics:
  * ATR-based volatility scaling
  * Market regime detection (trending/ranging)
  * Time-to-session-close risk adjustment
  * Current drawdown impact
  * Portfolio concentration limits

b) Kelly Criterion Implementation:
- Modified Kelly formula:
  * Use win probability from decision layer
  * Calculate expected return from model confidence
  * Adjust for transaction costs
  * Scale by volatility regime
  * Apply time decay as session end approaches

c) Position Size Optimization:
- Dynamic sizing based on:
  * Portfolio value
  * Current market volatility
  * Model confidence score
  * Recent trading performance
  * Time remaining in session

3. Risk Management Rules:

a) Time-Based Position Scaling:
```python
def calculate_time_decay(self, current_time):
    """Reduce position size as we approach session end"""
    time_to_close = self.session_cutoff - current_time
    if time_to_close < pd.Timedelta(hours=1):
        return exponential_decay_factor(time_to_close)
    return 1.0
```

b) Drawdown Protection:
```python
def adjust_for_drawdown(self, current_drawdown):
    """Reduce position size during drawdowns"""
    if current_drawdown > self.max_acceptable_drawdown:
        return logarithmic_reduction_factor(current_drawdown)
    return 1.0
```

4. Integration Points:

a) With Existing Code:
- Add to DecisionLayer class:
```python
def get_position_size(self, 
                     signal: str,
                     confidence: float,
                     market_state: Dict,
                     portfolio_state: Dict) -> float:
    """Calculate optimal position size"""
    return self.position_sizer.calculate_size(
        signal=signal,
        confidence=confidence,
        market_metrics=market_state,
        portfolio_metrics=portfolio_state
    )
```

b) Market State Integration:
- Use existing metrics:
  * Model confidence
  * Forecast variances
  * Rolling Sharpe ratio
  * Market volatility

5. Position Sizing Algorithm:

```plaintext
base_size = kelly_fraction * win_probability * (expected_return/expected_risk)
adjusted_size = base_size * 
                volatility_scalar * 
                time_remaining_scalar * 
                drawdown_scalar * 
                confidence_scalar
```

6. Overnight Risk Management:
- Forced position reduction schedule:
  * Start reducing positions 1 hour before session end
  * Accelerated reduction in last 30 minutes
  * Complete exit by 15 minutes before close
  * Exception handling for stuck positions

7. Optimization Strategy:
- Use walk-forward optimization for Kelly fraction:
  * Split historical data into training/validation periods
  * Optimize base Kelly fraction on training data
  * Validate on out-of-sample data
  * Use rolling optimization window

8. Implementation Considerations:

a) Memory Management:
- Leverage existing GPU optimization
- Batch process position calculations
- Reuse market state calculations

b) Risk Limits:
- Hard stops on position sizes
- Daily loss limits
- Sector exposure limits
- Volatility-based scaling

c) Performance Monitoring:
- Track realized vs. expected risk
- Monitor position sizing efficiency
- Calculate risk-adjusted returns

The next step would be implementing this design in code, ensuring GPU optimization and proper integration with your existing codebase. Would you like me to proceed with the actual implementation?