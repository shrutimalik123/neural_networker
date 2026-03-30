import random

def neural_networker():
    # 1. System Setup
    # Each connection has a 'Weight' (multiplier)
    dendrites = {
        "Alpha": 1.5,
        "Beta": 2.0,
        "Gamma": 0.5,
        "Delta": 3.0,
        "Epsilon": 1.2
    }
    
    base_signal = random.randint(5, 15)
    target_threshold = random.randint(30, 50)
    active_pathways = []
    current_signal = base_signal

    print("--- 🧠 THE NEURAL NETWORKER 🧠 ---")
    print(f"Base Signal Strength: {base_signal}")
    print(f"Target Output Threshold: {target_threshold}")
    print("Activate dendrites to multiply your signal. Don't overshoot!")

    # 2. Game Loop
    while current_signal < target_threshold:
        print(f"\nCURRENT SIGNAL: {current_signal:.2f} / TARGET: {target_threshold}")
        print("Available Dendrites (Weights):")
        for name, weight in dendrites.items():
            if name not in active_pathways:
                print(f" -> {name}: x{weight}")
        
        choice = input("\nSelect a Dendrite to activate (or 'Q' to fire signal): ").strip().title()

        if choice == 'Q':
            break
        
        if choice in dendrites and choice not in active_pathways:
            active_pathways.append(choice)
            current_signal *= dendrites[choice]
            print(f"⚡ {choice} activated! Signal boosted.")
        elif choice in active_pathways:
            print("⚠️ Pathway already active!")
        else:
            print("❓ Unknown pathway.")

    # 3. Final Calculation (The "Activation Function")
    print(f"\n--- FINAL SIGNAL: {current_signal:.2f} ---")
    
    # Victory logic: within 5 points of the threshold without going over by more than 2
    if target_threshold <= current_signal <= target_threshold + 5:
        print("✅ NEURON FIRED! Perfect calibration. You've reached the consciousness layer.")
    elif current_signal > target_threshold + 5:
        print("💥 SYSTEM OVERLOAD! Signal was too strong. Neural fried.")
    else:
        print("💤 UNDER THRESHOLD: The signal faded before reaching the core.")

neural_networker()
