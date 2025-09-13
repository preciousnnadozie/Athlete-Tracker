# Enhanced Athlete Performance Management System

A comprehensive smart contract built on Stacks blockchain for managing athlete registrations, performance tracking, leaderboard rankings, and NFT-based achievement awards with verification capabilities.

## Overview

This smart contract provides a complete ecosystem for managing athletic performance data, including athlete registration, performance recording, verification systems, leaderboards, and achievement-based NFT rewards. The system ensures data integrity through authorization controls and comprehensive validation.

## Features

### Core Functionality
- **Athlete Registration**: Comprehensive athlete profile management with validation
- **Performance Tracking**: Detailed performance record storage with metadata
- **Authorization System**: Multi-level access control for coaches and administrators
- **Verification System**: Performance record verification by authorized personnel
- **Leaderboard Rankings**: Sport-specific and event-specific ranking system
- **NFT Achievement System**: Milestone-based achievement awards

### Security Features
- Input validation for all parameters
- Authorization checks for sensitive operations
- Principal address validation
- Data integrity enforcement
- Error handling with descriptive constants

## Contract Structure

### Data Maps
- `registered-athletes`: Complete athlete profiles
- `athlete-performance-data`: Performance records with verification status
- `athlete-total-performances`: Performance counters per athlete
- `certified-coaching-staff`: Authorized coaching personnel
- `comprehensive-global-leaderboard`: Sport and event-specific rankings
- `nft-achievement-definitions`: Achievement system definitions
- `athlete-earned-achievements`: Individual achievement records

### Error Constants
- `ERR-UNAUTHORIZED-ACCESS` (u100): Access denied
- `ERR-ATHLETE-NOT-FOUND` (u101): Athlete not registered
- `ERR-ATHLETE-ALREADY-EXISTS` (u102): Duplicate registration
- `ERR-INVALID-PERFORMANCE-VALUE` (u103): Invalid performance data
- `ERR-INVALID-SPORT-TYPE` (u104): Invalid sport category
- `ERR-INVALID-TIME-VALUE` (u105): Invalid time value
- `ERR-INVALID-INPUT-PARAMETERS` (u106): Invalid input data

## Public Functions

### Athlete Management

#### `register-new-athlete`
Registers a new athlete with comprehensive profile validation.

**Parameters:**
- `athlete-principal-to-register`: Principal address of the athlete
- `athlete-full-name`: Full name (max 50 characters)
- `athlete-sport-category`: Sport category (max 20 characters)
- `athlete-current-age`: Athlete's age (1-150)

**Returns:** `(ok true)` on success

#### `record-athlete-performance`
Records a new performance entry for an athlete.

**Parameters:**
- `target-athlete-principal`: Athlete's principal address
- `competition-event-name`: Event name (max 50 characters)
- `measured-performance-value`: Performance value (positive integer)
- `performance-measurement-unit`: Unit of measurement (max 10 characters)

**Authorization:** Athlete, authorized coach, or system administrator

**Returns:** `(ok { performance-record-id: uint, current-leaderboard-rank: uint })`

#### `verify-athlete-performance`
Verifies the authenticity of a performance record.

**Parameters:**
- `target-athlete-principal`: Athlete's principal address
- `target-record-id`: Performance record ID to verify

**Authorization:** System administrator or authorized coach

**Returns:** `(ok true)` on success

#### `deactivate-athlete-profile`
Deactivates an athlete's profile while preserving data.

**Parameters:**
- `athlete-principal-to-deactivate`: Athlete's principal address

**Authorization:** Athlete themselves or system administrator

**Returns:** `(ok true)` on success

### Authorization Management

#### `authorize-coaching-staff`
Grants coaching authorization to qualified personnel.

**Parameters:**
- `coach-principal-to-authorize`: Coach's principal address

**Authorization:** System administrator only

**Returns:** `(ok true)` on success

#### `revoke-coaching-authorization`
Revokes coaching staff authorization.

**Parameters:**
- `coach-principal-to-revoke`: Coach's principal address

**Authorization:** System administrator only

**Returns:** `(ok true)` on success

### Achievement System

#### `initialize-default-achievements`
Initializes the default achievement system with predefined milestones.

**Authorization:** System administrator only

**Default Achievements:**
- First Steps: Record first performance
- Consistent Performer: Record 10 performances
- Verified Athlete: Get 5 verified records

**Returns:** `(ok true)` on success

#### `award-athlete-achievement`
Awards an achievement to a deserving athlete.

**Parameters:**
- `target-athlete-principal`: Athlete's principal address
- `achievement-id-to-award`: Achievement ID to award
- `triggering-performance-record`: Optional performance record that triggered the achievement

**Authorization:** System administrator or authorized coach

**Returns:** `(ok true)` on success

## Read-Only Functions

### Athlete Information
- `get-complete-athlete-profile`: Retrieve full athlete profile
- `get-total-athlete-performances`: Get athlete's performance count
- `check-athlete-active-status`: Check if athlete is active
- `get-most-recent-athlete-performance`: Get latest performance record
- `get-athlete-first-performance`: Get first recorded performance

### Performance Data
- `get-specific-performance-record`: Retrieve specific performance record
- `get-performance-record-by-id`: Direct performance lookup by ID
- `verify-performance-record-existence`: Check if record exists
- `check-performance-verification-status`: Check verification status

### Leaderboard System
- `get-leaderboard-entry-by-rank`: Retrieve leaderboard entry by rank
- `get-total-leaderboard-entries`: Get total entries for sport/event

### Authorization Checks
- `check-coaching-authorization-status`: Verify coaching authorization
- `get-system-administrator-principal`: Get admin principal

### Achievement System
- `check-athlete-has-achievement`: Check if athlete has specific achievement
- `get-detailed-athlete-achievement`: Get achievement details
- `get-achievement-definition-details`: Get achievement definition
- `get-athlete-total-achievements`: Get total achievements earned

### System Information
- `get-current-global-performance-count`: Get global performance counter

## Data Validation

The contract implements comprehensive input validation:

### Principal Validation
- Prevents null or invalid principal addresses
- Validates against system reserved addresses

### Numeric Validation
- Age range validation (1-150)
- Performance value validation (positive integers)
- ID validation for record lookups

### String Validation
- Length validation for all string inputs
- Content validation for sport categories and names
- Measurement unit validation

## Authorization Levels

### System Administrator
- Complete system control
- Can authorize/revoke coaching staff
- Can verify performance records
- Can award achievements
- Set during contract deployment

### Authorized Coaches
- Can record athlete performances
- Can verify performance records
- Can award achievements
- Must be authorized by system administrator

### Athletes
- Can record their own performances
- Can deactivate their own profiles
- Can view their own data

### Public Users
- Can view public athlete profiles
- Can access leaderboard information
- Can view achievement definitions

## Usage Examples

### Register an Athlete
```clarity
(contract-call? .athlete-management register-new-athlete 
  'SP1234567890ABCDEF 
  "John Doe" 
  "Track and Field" 
  u25)
```

### Record a Performance
```clarity
(contract-call? .athlete-management record-athlete-performance 
  'SP1234567890ABCDEF 
  "100m Sprint" 
  u1023 
  "seconds")
```

### Verify a Performance
```clarity
(contract-call? .athlete-management verify-athlete-performance 
  'SP1234567890ABCDEF 
  u1)
```

### Award an Achievement
```clarity
(contract-call? .athlete-management award-athlete-achievement 
  'SP1234567890ABCDEF 
  u1 
  (some u1))
```

## Deployment Instructions

1. Deploy the contract to Stacks blockchain
2. The deploying address becomes the system administrator
3. Initialize default achievements using `initialize-default-achievements`
4. Authorize coaching staff as needed
5. Begin athlete registration and performance tracking

## Security Considerations

- All sensitive operations require proper authorization
- Input validation prevents malicious data entry
- Principal validation prevents unauthorized access
- Error handling provides clear feedback
- Data integrity is maintained through validation checks