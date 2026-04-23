# Python-data-automation
• Implemented data validation, conditional logic, and categorized transaction analysis to improve accuracy and simulate real-world retail decision-making workflows
# Bookstore Gift Card & Membership Analytics System

## Overview
This project is a Python-based automation system designed to simulate and streamline end-of-day retail operations for a bookstore. The system processes customer transactions, calculates financial metrics, and generates actionable business insights through an automated reporting workflow.

## Problem
Retail businesses often rely on manual processes to track daily transactions, calculate service fees, and evaluate customer membership performance. This can lead to inefficiencies, errors, and missed insights.

## Approach
- Built a modular Python application to simulate real-time transaction processing
- Implemented input validation and error handling for reliable data collection
- Automated calculations for:
  - Gift card revenue
  - Service fees
  - Membership discounts
  - Loyalty points
- Categorized transactions into value segments for analysis
- Generated an end-of-day summary report with built-in business advisory insights

## Tools & Technologies
- Python
- Data Processing & Automation
- Input Validation & Error Handling
- Business Logic Implementation

## Results
- Automated tracking of daily revenue and service fees
- Provided insights into customer purchasing behavior (e.g., high-value transactions)
- Identified membership trends and reward distribution
- Generated actionable recommendations based on transaction data

## Key Takeaways
- Strengthened skills in Python automation and modular programming
- Gained experience translating business processes into technical workflows
- Learned how to build systems that produce both data outputs and business insights

def get_customer_count():
    """Get the daily customer count from the user."""
    while True:
        try:
            count = int(input("How many customers to process today? "))
            if count >= 1:
                return count
            else:
                print("Please enter a number >= 1.")
        except ValueError:
            print("Invalid input. Please enter a whole number.")


def process_gift_cards(service_fee_rate=0.02):
    """Process gift card purchases for one customer."""
    total_card_value = 0.0
    total_service_fees = 0.0
    count_under_25 = 0
    count_25_to_50 = 0
    count_over_50 = 0
    
  while True:
        try:
            num_cards = int(input("  How many gift cards did this customer buy? "))
            if num_cards >= 0:
                break
            else:
                print("  Please enter a number >= 0.")
        except ValueError:
            print("  Invalid input. Please enter a whole number.")
    
  if num_cards == 0:
        return total_card_value, total_service_fees, count_under_25, count_25_to_50, count_over_50
    
  for i in range(num_cards):
        while True:
            try:
                card_amount = float(input(f"    Enter amount for gift card #{i+1}: $"))
                if card_amount > 0:
                    break
                else:
                    print("    Please enter an amount > 0.")
            except ValueError:
                print("    Invalid input. Please enter a number.")
        
  # Calculate service fee
   service_fee = card_amount * service_fee_rate
        total_card_value += card_amount
        total_service_fees += service_fee
        
   # Count cards by value bucket
  if card_amount < 25:
            count_under_25 += 1
        elif card_amount <= 50:
            count_25_to_50 += 1
        else:
            count_over_50 += 1
    
  return total_card_value, total_service_fees, count_under_25, count_25_to_50, count_over_50


def process_membership(purchase_total):
    """Process membership activity for one customer."""
    points_earned = 0
    discount_amount = 0.0
    net_total = purchase_total
    member_count = 0
    members_over_500_points = 0
    
  is_member = input("  Is this customer a member? (yes/no): ").strip().lower()
    
  if is_member not in ['yes', 'y']:
        return points_earned, discount_amount, net_total, member_count, members_over_500_points
    
  member_count = 1
    
  # Get membership tier
  while True:
        tier = input("  Enter membership tier (Silver/Gold/Platinum): ").strip().lower()
        if tier in ['silver', 'gold', 'platinum']:
            break
        else:
            print("  Please enter exactly 'Silver', 'Gold', or 'Platinum' (case-insensitive).")
    
  # Calculate points and discount based on tier
  if tier == 'silver':
        points_earned = int(purchase_total * 2)
        discount_rate = 0.0
    elif tier == 'gold':
        points_earned = int(purchase_total * 3)
        discount_rate = 0.05
    else:  # platinum
        points_earned = int(purchase_total * 5)
        discount_rate = 0.10
    
   # Apply discount
  discount_amount = purchase_total * discount_rate
    net_total = purchase_total - discount_amount
    
  # Check if member earned over 500 points
  if points_earned > 500:
        members_over_500_points = 1
    
  return points_earned, discount_amount, net_total, member_count, members_over_500_points


def display_report(total_revenue, total_fees, count_under_25, count_25_to_50, 
                   count_over_50, total_points, total_discounts, member_count, 
                   members_over_500_points, total_cards):
    """Display the end-of-day report."""
    print("\n" + "="*60)
    print("END-OF-DAY REPORT")
    print("="*60)
    
   print(f"\nTotal gift-card revenue:          ${total_revenue:>12,.2f}")
    print(f"Total service fees:               ${total_fees:>12,.2f}")
    
  print(f"\nGift card counts by value:")
    print(f"  Under $25:                      {count_under_25:>12}")
    print(f"  $25-$50:                        {count_25_to_50:>12}")
    print(f"  Over $50:                       {count_over_50:>12}")
    
   print(f"\nTotal membership points issued:   {total_points:>12,}")
    print(f"Total discounts issued:           ${total_discounts:>12,.2f}")
    
   # Advisory messages
  print("\nADVISORY MESSAGES:")
    
   # Advisory 1: Check if more than half of members earned over 500 points
  if member_count > 0 and members_over_500_points > member_count / 2:
        print("  • Consider promoting more customers to Gold tier if more than")
        print("    half of today's members earned over 500 points.")
    
   # Advisory 2: Check if more than 40% of cards sold were over $50
  if total_cards > 0 and count_over_50 > total_cards * 0.4:
        print("  • Gift-card sales strong in high-value range")
        print("  More than 40% of all gift cards sold today were over $50.")
    
  print("="*60)


def main():
    """Main function to coordinate the workflow."""
    # Welcome banner
    print("="*60)
    print("BOOKSTORE GIFT & MEMBERSHIP MANAGER")
    print("="*60)
    print()
    
  # Get customer count
  customer_count = get_customer_count()
    
  # Initialize day-to-date totals
  total_revenue = 0.0
    total_fees = 0.0
    total_cards_under_25 = 0
    total_cards_25_to_50 = 0
    total_cards_over_50 = 0
    total_points = 0
    total_discounts = 0.0
    total_member_count = 0
    total_members_over_500_points = 0
    
  # Process each customer
  for customer_num in range(1, customer_count + 1):
        print(f"\n--- Processing Customer #{customer_num} ---")
        
  # Process gift cards
  card_value, service_fees, under_25, between_25_50, over_50 = process_gift_cards()
        
   # Process membership (use card_value as purchase_total)
  points, discount, net_total, is_member, over_500 = process_membership(card_value)
        
   # Accumulate totals
  total_revenue += card_value
        total_fees += service_fees
        total_cards_under_25 += under_25
        total_cards_25_to_50 += between_25_50
        total_cards_over_50 += over_50
        total_points += points
        total_discounts += discount
        total_member_count += is_member
        total_members_over_500_points += over_500
    
   # Calculate total cards sold
  total_cards = total_cards_under_25 + total_cards_25_to_50 + total_cards_over_50
    
  # Display the end-of-day report
  display_report(total_revenue, total_fees, total_cards_under_25, 
                   total_cards_25_to_50, total_cards_over_50, total_points, 
                   total_discounts, total_member_count, 
                   total_members_over_500_points, total_cards)


# Run the program
main()



