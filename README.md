# ATM-cash-denomination
def atm_cash(amount):
    # Available denominations (you can modify this list as per requirement)
    denominations = [2000, 500, 200, 100]
    
    # Dictionary to store the result
    notes_count = {}
    
   for note in denominations:
        if amount >= note:
            notes_count[note] = amount // note
            amount = amount % note
    
    if amount != 0:
        print("Amount cannot be dispensed with available denominations.")
    else:
        print("Cash Denomination:")
        for note, count in notes_count.items():
            print(f"{note} x {count}")

# Example usage
withdraw_amount = int(input("Enter the amount to withdraw: "))
atm_cash(withdraw_amount)
