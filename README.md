
# Electronics Hardware Quality Control
# Week 4: Quality Evaluation and Root Cause Analysis

total_boards = 1000
defective_boards = 80
passed_boards = total_boards - defective_boards

defect_types = {
    "Solder Joint Defects": 35,
    "PCB Connection Issues": 20,
    "Component Misalignment": 15,
    "Short Circuit": 10
}

defect_rate = (defective_boards / total_boards) * 100
first_pass_yield = (passed_boards / total_boards) * 100

print("ELECTRONICS QUALITY CONTROL REPORT")
print("----------------------------------")

print("Total Boards:", total_boards)
print("Defective Boards:", defective_boards)
print("Passed Boards:", passed_boards)

print("\nDefect Rate:", round(defect_rate, 2), "%")
print("First Pass Yield:", round(first_pass_yield, 2), "%")

print("\nDEFECT ANALYSIS")
for defect, count in defect_types.items():
    percentage = (count / defective_boards) * 100
    print(defect, ":", count, "(", round(percentage, 2), "%)")

print("\nROOT CAUSE ANALYSIS")
print("1. Improper soldering process")
print("2. PCB inspection issues")
print("3. Component placement errors")

print("\nIMPROVEMENT PLAN")
print("1. Improve soldering process control")
print("2. Perform regular PCB inspections")
print("3. Train production operators")
print("4. Monitor defect rates regularly")

print("\nQuality Evaluation Completed!")

