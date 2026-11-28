import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import streamlit as st

st.set_page_config(page_title="COVID-19 Data Explorer", layout="wide")


@st.cache_data
def load_data():
    df = pd.read_csv("covid_19_dataset.csv")
    df = df.drop(columns=["Date"])  # not a real per-country date
    df["Deaths / 100 Recovered"] = df["Deaths / 100 Recovered"].replace(
        [np.inf, -np.inf], np.nan
    )
    return df


df = load_data()

st.title("COVID-19 Data Explorer")
st.caption(
    "Country-level snapshot (around late July 2020), 187 countries. "
    "Death rate = deaths per 100 confirmed cases, so it depends on how much testing was done."
)

# ---- Sidebar controls ----
st.sidebar.header("Filters")
regions = sorted(df["WHO Region"].unique())
selected_regions = st.sidebar.multiselect("WHO region", regions, default=regions)

metric = st.sidebar.selectbox(
    "Rank countries by",
    [
        "Confirmed",
        "Deaths",
        "Recovered",
        "Active",
        "Deaths / 100 Cases",
        "Recovered / 100 Cases",
        "1 week % increase",
    ],
)
top_n = st.sidebar.slider("Number of countries", 5, 25, 10)
min_cases = st.sidebar.number_input(
    "Minimum confirmed cases", min_value=0, value=10000, step=1000,
    help="Rates for countries with very few cases can be misleading.",
)

filtered = df[df["WHO Region"].isin(selected_regions) & (df["Confirmed"] >= min_cases)]

# ---- Top countries chart ----
st.subheader(f"Top {top_n} countries by {metric}")
if filtered.empty:
    st.warning("No countries match these filters.")
else:
    top = filtered.nlargest(top_n, metric)
    fig, ax = plt.subplots(figsize=(10, 5))
    ax.barh(top["Country/Region"], top[metric])
    ax.invert_yaxis()
    ax.set_xlabel(metric)
    plt.tight_layout()
    st.pyplot(fig)

# ---- Region comparison ----
st.subheader("WHO region comparison")
region = df.groupby("WHO Region")[["Confirmed", "Deaths", "Recovered"]].sum()
region["Death rate (per 100 cases)"] = (region["Deaths"] / region["Confirmed"] * 100).round(2)
region = region.sort_values("Confirmed", ascending=False)

col1, col2 = st.columns(2)
with col1:
    st.bar_chart(region["Confirmed"])
with col2:
    st.dataframe(region)

# ---- Data table ----
st.subheader("Data")
st.dataframe(filtered.sort_values(metric, ascending=False))
