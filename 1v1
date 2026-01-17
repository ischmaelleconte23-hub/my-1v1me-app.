import streamlit as st

# App Branding
st.set_page_config(page_title="1v1Me Predictor", page_icon="🎯")
st.title("🎯 1v1Me FC & Madden Predictor")

# Sidebar for Bankroll Management
st.sidebar.header("💰 Bankroll")
total_funds = st.sidebar.number_input("Wallet Balance ($)", 0.0, 10000.0, 100.0)
fraction = st.sidebar.slider("Risk (Fractional Kelly)", 0.05, 0.5, 0.25)

# Main Input Section
col1, col2 = st.columns(2)
with col1:
    st.subheader("Player A")
    p1_name = st.text_input("Name", "EthxnH")
    p1_gf = st.number_input(f"{p1_name} Avg Goals For", 0.0, 50.0, 4.6)
    p1_ga = st.number_input(f"{p1_name} Avg Goals Against", 0.0, 50.0, 2.4)
    p1_win = st.slider(f"{p1_name} Win %", 0, 100, 78) / 100

with col2:
    st.subheader("Player B")
    p2_name = st.text_input("Name ", "1mpactz")
    p2_gf = st.number_input(f"{p2_name} Avg Goals For ", 0.0, 50.0, 4.1)
    p2_ga = st.number_input(f"{p2_name} Avg Goals Against ", 0.0, 50.0, 3.7)
    p2_win = st.slider(f"{p2_name} Win % ", 0, 100, 58) / 100

st.divider()
odds = st.number_input("App Multiplier (e.g. 1.89)", 1.0, 10.0, 1.89)

if st.button("📊 Calculate Value"):
    # Score Prediction Math
    p1_xg = (p1_gf + p2_ga) / 2
    p2_xg = (p2_gf + p1_ga) / 2
    margin = p1_xg - p2_xg
    
    # Kelly Stake Math
    b = odds - 1
    p = p1_win if margin > 0 else p2_win
    kelly = ((b * p) - (1 - p)) / b
    recommended_cash = max(0, total_funds * (kelly * fraction))

    # UI Display
    st.subheader(f"Projected Score: {round(p1_xg, 1)} - {round(p2_xg, 1)}")
    st.metric("Recommended Stake", f"${round(recommended_cash, 2)}")
    st.info(f"Target: {p1_name if margin > 0 else p2_name} to win by {round(abs(margin), 1)}")
