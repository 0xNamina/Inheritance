# Inheritance

Employee hierarchy system demonstrating inheritance patterns with abstract contracts and multiple inheritance.

## Description

This contract suite demonstrates various inheritance patterns in Solidity including abstract contracts, single inheritance, multiple inheritance, and contract composition. It models an employee management system with different employee types and management structures.

## Contract Architecture

- **Employee** - Abstract base contract defining common employee properties
- **Salaried** - Inherits from Employee for salary-based employees
- **Hourly** - Inherits from Employee for hourly-rate employees  
- **Manager** - Manages employee reports and team structures
- **Salesperson** - Inherits from Hourly for sales team members
- **EngineeringManager** - Multiple inheritance from Salaried and Manager
- **InheritanceSubmission** - Final submission contract linking deployed contracts

## Deployment Instructions

**Deploy in this exact order:**

1. **Deploy Salesperson** with parameters:
   - `_IDNUMBER`: `55555`
   - `_MANAGERID`: `12345`
   - `_HOURLYRATE`: `20`

2. **Deploy EngineeringManager** with parameters:
   - `_IDNUMBER`: `54321`
   - `_MANAGERID`: `11111`
   - `_ANNUALSALARY`: `200000`

3. **Deploy InheritanceSubmission** with parameters:
   - `_SALESPERSON`: `[Address of deployed Salesperson contract]`
   - `_ENGINEERINGMANAGER`: `[Address of deployed EngineeringManager contract]`

## Key Features

- **Abstract Contract**: Employee cannot be instantiated directly
- **Virtual Functions**: getAnnualCost() implemented differently by each type
- **Multiple Inheritance**: EngineeringManager inherits from both Salaried and Manager
- **Constructor Chaining**: Proper parameter passing through inheritance chain

## Submit Exercise

[📖 Submit Inheritance Exercise](https://docs.base.org/learn/inheritance/inheritance-exercise)
