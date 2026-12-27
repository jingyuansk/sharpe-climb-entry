# Anchor-heavy blend rebalance

Reweight the daily reference blend toward the anchor sleeve (ANCHOR_W 0.35 -> 0.65),
raise the outer head weight (0.3 -> 0.5), trim anchor momentum share (0.2 -> 0.1),
raise primary momentum share (0.06 -> 0.2) with faster damping (0.55 -> 0.3),
and adjust QP risk aversion (anchor gamma 12.2 -> 9, primary gamma 11.6 -> 15).

On the 32 public sample paths this lifts Sharpe 6.70 -> 6.83 (paired delta +0.135,
SE 0.092), mean gross 0.547 -> 0.565, turnover 1.036x head, delta at 2x costs +0.128.
