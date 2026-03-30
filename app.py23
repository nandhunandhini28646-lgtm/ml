import streamlit as st
import pandas as pd
import numpy as np
import joblib
import matplotlib.pyplot as plt

# Load the trained pipeline
model = joblib.load('mental_health_model.pkl')

# --- Simple CSS ---
st.set_page_config(page_title="Mental Wellness Check", layout="wide")
st.markdown("""
<style>
    .main-header {
        background: linear-gradient(135deg, #6B8E9B 0%, #A7C5D3 100%);
        padding: 2rem;
        border-radius: 20px;
        color: white;
        text-align: center;
        margin-bottom: 2rem;
    }
    .result-card {
        background: linear-gradient(135deg, #f8f9fa, #e9ecef);
        padding: 2rem;
        border-radius: 20px;
        margin: 2rem 0;
        text-align: center;
        animation: fadeIn 0.5s;
    }
    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }
    .tip-box {
        background: white;
        padding: 1rem;
        margin: 0.5rem 0;
        border-radius: 10px;
        border-left: 4px solid #5D9B9B;
        box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    }
</style>
""", unsafe_allow_html=True)

# Header
st.markdown('<div class="main-header"><h1>🌿 Mental Wellness Check</h1><p>10 quick questions - Get your personalized wellness tips</p></div>', unsafe_allow_html=True)

# --- Simple Form with 10 Questions ---
with st.form("mental_health_form"):
    col1, col2 = st.columns(2)
    
    with col1:
        age = st.number_input("Age", min_value=18, max_value=100, value=30)
        sleep_hours = st.number_input("Sleep hours per night", min_value=0.0, max_value=24.0, value=7.0)
        exercise = st.selectbox("Exercise", ["Never", "1-2 times/week", "3-4 times/week", "5+ times/week"])
        work_stress = st.slider("Work stress (1-10)", 1, 10, 5)
        social_media = st.number_input("Social media (hrs/day)", min_value=0.0, max_value=24.0, value=2.0)
    
    with col2:
        gender = st.selectbox("Gender", ["Female", "Male", "Other"])
        work_hours = st.number_input("Work hours/week", min_value=0, max_value=168, value=40)
        diet_quality = st.selectbox("Diet quality", ["Poor", "Average", "Good", "Excellent"])
        financial_stress = st.slider("Financial stress (1-10)", 1, 10, 5)
        caffeine = st.number_input("Caffeine drinks/day", min_value=0, max_value=20, value=2)
    
    submitted = st.form_submit_button("Get My Tips 🌟")

# --- 10 Simple Daily Life Tips ---
def get_10_tips(risk_level, sleep_hours, exercise, diet_quality, social_media, caffeine, work_stress, financial_stress):
    tips = []
    
    # 10 simple daily tips
    tips.append("🌙 **1. Sleep 7-8 hours** - Go to bed at the same time daily")
    tips.append("🚶 **2. Walk 10 minutes** - Take a short walk outdoors, even around your home")
    tips.append("💧 **3. Drink water** - Stay hydrated throughout the day")
    tips.append("🍎 **4. Eat one healthy meal** - Add fruits or vegetables to your plate")
    tips.append("🧘 **5. Deep breaths** - Take 5 deep breaths when stressed")
    tips.append("📱 **6. Phone break** - Put your phone away for 1 hour")
    tips.append("💬 **7. Talk to someone** - Message or call a friend")
    tips.append("📝 **8. Write 3 good things** - Note what went well today")
    tips.append("🎵 **9. Listen to music** - Play your favorite calming songs")
    tips.append("😊 **10. Smile** - Smile at yourself in the mirror")
    
    # Personalized tips based on responses
    if sleep_hours < 7:
        tips.append("💤 **Bonus**: Try sleeping 30 mins earlier tonight")
    if exercise == "Never":
        tips.append("🏃 **Bonus**: Start with 5-minute stretching")
    if diet_quality in ["Poor", "Average"]:
        tips.append("🥗 **Bonus**: Add one vegetable to your next meal")
    if social_media > 3:
        tips.append("📵 **Bonus**: Try 30 mins no phone before bed")
    if caffeine > 3:
        tips.append("☕ **Bonus**: Replace one coffee with herbal tea")
    if work_stress > 7:
        tips.append("⏸️ **Bonus**: Take a 5-min break every hour")
    if financial_stress > 7:
        tips.append("💰 **Bonus**: Focus on one small financial goal")
    
    return tips[:10]  # Return only top 10 tips

# --- When form is submitted ---
if submitted:
    # Default values for other features
    defaults = {
        'country': "Other", 'education': "Bachelor", 'marital_status': "Single",
        'income_level': "Middle", 'employment_status': "Full-time", 'remote_work': "No",
        'job_satisfaction': 5, 'work_life_balance': 5, 'ever_bullied': "0",
        'company_support': "No", 'hobby_time': 5, 'screen_time': 5,
        'symptom': 1, 'family_history': 0, 'prev_diagnosed': 0,
        'ever_sought_treatment': 0, 'on_therapy': 0, 'on_medication': 0,
        'trauma_history': 0, 'social_support': 5, 'close_friends': 3,
        'feel_understood': 5, 'loneliness': 5, 'discuss_mental': "Never",
        'alcohol': "Rarely", 'smoking': "Never"
    }
    
    # Create input data
    input_data = pd.DataFrame([[
        age, gender, defaults['country'], defaults['education'], defaults['marital_status'],
        defaults['income_level'], defaults['employment_status'], work_hours, defaults['remote_work'],
        defaults['job_satisfaction'], work_stress, defaults['work_life_balance'],
        defaults['ever_bullied'], defaults['company_support'], exercise, sleep_hours,
        caffeine, defaults['alcohol'], defaults['smoking'], defaults['screen_time'],
        social_media, defaults['hobby_time'], diet_quality, financial_stress,
        defaults['symptom'], defaults['symptom'], defaults['symptom'], defaults['symptom'],
        defaults['symptom'], defaults['symptom'], defaults['symptom'], defaults['symptom'],
        defaults['symptom'], defaults['symptom'], defaults['symptom'], defaults['symptom'],
        defaults['symptom'], defaults['symptom'], defaults['symptom'], defaults['family_history'],
        defaults['prev_diagnosed'], defaults['ever_sought_treatment'], defaults['on_therapy'],
        defaults['on_medication'], defaults['trauma_history'], defaults['social_support'],
        defaults['close_friends'], defaults['feel_understood'], defaults['loneliness'],
        defaults['discuss_mental']
    ]], columns=[
        'Age', 'Gender', 'Country', 'Education', 'Marital_Status', 'Income_Level',
        'Employment_Status', 'Work_Hours_Per_Week', 'Remote_Work', 'Job_Satisfaction',
        'Work_Stress_Level', 'Work_Life_Balance', 'Ever_Bullied_At_Work', 'Company_Mental_Health_Support',
        'Exercise_Per_Week', 'Sleep_Hours_Night', 'Caffeine_Drinks_Day', 'Alcohol_Frequency', 'Smoking',
        'Screen_Time_Hours_Day', 'Social_Media_Hours_Day', 'Hobby_Time_Hours_Week', 'Diet_Quality',
        'Financial_Stress', 'Feeling_Sad_Down', 'Loss_Of_Interest', 'Sleep_Trouble', 'Fatigue',
        'Poor_Appetite_Or_Overeating', 'Feeling_Worthless', 'Concentration_Difficulty', 'Anxious_Nervous',
        'Panic_Attacks', 'Mood_Swings', 'Irritability', 'Obsessive_Thoughts', 'Compulsive_Behavior',
        'Self_Harm_Thoughts', 'Suicidal_Thoughts', 'Family_History_Mental_Illness', 'Previously_Diagnosed',
        'Ever_Sought_Treatment', 'On_Therapy_Now', 'On_Medication', 'Trauma_History', 'Social_Support',
        'Close_Friends_Count', 'Feel_Understood', 'Loneliness', 'Discuss_Mental_Health'
    ])
    
    # Predict
    probability = model.predict_proba(input_data)[0][1]
    
    # Determine risk level
    if probability < 0.33:
        risk = "Low 😊"
        message = "You're doing well! Keep these habits."
    elif probability < 0.66:
        risk = "Medium 😐"
        message = "Small changes can help you feel better."
    else:
        risk = "High 😟"
        message = "Consider reaching out to someone you trust."
    
    # --- Show Result ---
    st.markdown(f"""
    <div class="result-card">
        <h2>Your Wellness Score</h2>
        <div style="font-size: 3rem; margin: 1rem;">{risk}</div>
        <div style="font-size: 1.2rem;">{message}</div>
        <div style="margin-top: 1rem;">Probability: {probability:.1%}</div>
    </div>
    """, unsafe_allow_html=True)
    
    # Progress bar
    st.progress(float(probability))
    
    # --- Calculate scores for charts ---
    # Convert to scores (higher is better)
    sleep_score = min(10, sleep_hours / 8 * 10)
    ex_map = {"Never": 2, "1-2 times/week": 5, "3-4 times/week": 8, "5+ times/week": 10}
    exercise_score = ex_map[exercise]
    diet_map = {"Poor": 3, "Average": 6, "Good": 8, "Excellent": 10}
    diet_score = diet_map[diet_quality]
    work_score = 11 - work_stress
    financial_score = 11 - financial_stress
    social_score = max(0, 10 - social_media)
    caffeine_score = max(0, 10 - caffeine)
    
    # --- 3 DIFFERENT CHARTS ---
    st.markdown("### 📊 Your Wellness Dashboard - 3 Views")
    
    # Chart 1: Bar Chart - Overall Wellness Areas
    st.markdown("#### 1️⃣ Bar Chart: Your Wellness Scores")
    fig1, ax1 = plt.subplots(figsize=(10, 5))
    
    categories = ['Sleep', 'Exercise', 'Diet', 'Work Life', 'Finance', 'Social Media', 'Caffeine']
    scores = [sleep_score, exercise_score, diet_score, work_score, financial_score, social_score, caffeine_score]
    colors = ['#5D9B9B', '#98D8C8', '#F7DC6F', '#FFA07A', '#FF6B6B', '#BB8FCE', '#6B8E9B']
    
    bars = ax1.bar(categories, scores, color=colors, edgecolor='white', linewidth=2)
    ax1.set_ylim(0, 10)
    ax1.set_ylabel('Score (0-10)', fontsize=12)
    ax1.set_title('Wellness Areas Assessment', fontsize=14, fontweight='bold')
    ax1.axhline(y=7, color='green', linestyle='--', alpha=0.5, label='Good target')
    ax1.legend()
    
    # Add score labels on bars
    for bar, score in zip(bars, scores):
        height = bar.get_height()
        ax1.text(bar.get_x() + bar.get_width()/2., height + 0.2, f'{score:.1f}', 
                ha='center', fontsize=10, fontweight='bold')
    
    st.pyplot(fig1)
    plt.close(fig1)
    
    # Chart 2: Pie Chart - Lifestyle Balance Distribution
    st.markdown("#### 2️⃣ Pie Chart: How You Spend Your Day")
    fig2, ax2 = plt.subplots(figsize=(8, 8))
    
    # Calculate time distribution
    work_time = min(16, work_hours / 7)  # Average per day
    sleep_time = sleep_hours
    social_time = social_media
    exercise_time = 0.5 if exercise != "Never" else 0  # 30 mins on exercise days
    if exercise == "1-2 times/week":
        exercise_time = 0.2
    elif exercise == "3-4 times/week":
        exercise_time = 0.4
    elif exercise == "5+ times/week":
        exercise_time = 0.6
    
    other_time = 24 - (work_time + sleep_time + social_time + exercise_time)
    
    labels = ['Work/Study', 'Sleep', 'Social Media', 'Exercise', 'Other Activities']
    sizes = [work_time, sleep_time, social_time, exercise_time, other_time]
    colors_pie = ['#FF6B6B', '#5D9B9B', '#BB8FCE', '#98D8C8', '#F7DC6F']
    explode = (0.05, 0.05, 0.05, 0.05, 0)
    
    wedges, texts, autotexts = ax2.pie(sizes, explode=explode, labels=labels, colors=colors_pie,
                                        autopct='%1.1f%%', startangle=90, textprops={'fontsize': 10})
    ax2.set_title('Daily Time Distribution', fontsize=14, fontweight='bold')
    
    st.pyplot(fig2)
    plt.close(fig2)
    
    # Chart 3: Radar Chart - Stress & Wellness Balance
    st.markdown("#### 3️⃣ Radar Chart: Stress & Wellness Balance")
    fig3 = plt.figure(figsize=(8, 8))
    ax3 = fig3.add_subplot(111, projection='polar')
    
    # Categories for radar chart
    categories_radar = ['Sleep\nQuality', 'Work-Life\nBalance', 'Financial\nPeace', 'Social\nWellness', 'Physical\nHealth', 'Stress\nManagement']
    
    # Calculate scores (0-10 scale)
    sleep_quality = sleep_score
    work_balance = work_score
    financial_peace = financial_score
    social_wellness = max(0, 10 - social_media) + (exercise_score / 2)
    social_wellness = min(10, social_wellness)
    physical_health = (exercise_score + diet_score) / 2
    stress_mgmt = (work_score + financial_score) / 2
    
    values = [sleep_quality, work_balance, financial_peace, social_wellness, physical_health, stress_mgmt]
    
    # Number of variables
    N = len(categories_radar)
    
    # Compute angles for each category
    angles = [n / float(N) * 2 * np.pi for n in range(N)]
    angles += angles[:1]  # Close the loop
    
    # Add values to close the loop
    values += values[:1]
    
    # Plot
    ax3.plot(angles, values, 'o-', linewidth=2, color='#5D9B9B', markersize=8)
    ax3.fill(angles, values, alpha=0.25, color='#98D8C8')
    
    # Set category labels
    ax3.set_xticks(angles[:-1])
    ax3.set_xticklabels(categories_radar, fontsize=10)
    
    # Set y-axis limits
    ax3.set_ylim(0, 10)
    ax3.set_yticks(range(0, 11, 2))
    ax3.set_yticklabels(range(0, 11, 2), fontsize=8)
    ax3.grid(True)
    
    # Add title
    ax3.set_title('Wellness Balance Radar Chart', fontsize=14, fontweight='bold', pad=20)
    
    st.pyplot(fig3)
    plt.close(fig3)
    
    # --- 10 Simple Daily Tips ---
    st.markdown("### 🌟 10 Simple Tips for Better Mental Health")
    
    tips = get_10_tips(risk, sleep_hours, exercise, diet_quality, social_media, 
                       caffeine, work_stress, financial_stress)
    
    # Display tips in 2 columns
    col1, col2 = st.columns(2)
    for i, tip in enumerate(tips):
        if i < 5:
            with col1:
                st.markdown(f'<div class="tip-box">{tip}</div>', unsafe_allow_html=True)
        else:
            with col2:
                st.markdown(f'<div class="tip-box">{tip}</div>', unsafe_allow_html=True)
    
    # --- Simple Daily Routine ---
    with st.expander("📅 **Simple Daily Routine**"):
        st.markdown("""
        **Morning (5 min)**
        - Stretch or deep breaths
        - Drink water
        - Say something positive to yourself
        
        **Afternoon (10 min)**
        - Take a short walk
        - Eat a healthy snack
        - Check in with a friend
        
        **Evening (10 min)**
        - Put away screens 1 hour before bed
        - Write 3 good things from today
        - Relax with music or reading
        """)
    
    # --- Quick Metrics ---
    st.markdown("### 📈 Quick Stats")
    col1, col2, col3, col4 = st.columns(4)
    col1.metric("Sleep", f"{sleep_hours} hrs", delta=None)
    col2.metric("Exercise", exercise, delta=None)
    col3.metric("Stress Level", f"{work_stress}/10", delta=None)
    col4.metric("Screen Time", f"{social_media} hrs", delta=None)
    
    # Simple reminder
    st.info("💙 **Remember**: Small steps every day make a big difference. Be kind to yourself!", icon="💡")