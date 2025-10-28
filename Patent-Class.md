# SelfPlayingGame_Engine Documentation: `Patent` Class

## Overview

The `Patent` class in the `selfPlayingGame_Engine` project is designed to manage patent-related data and operations. Below is a summary of its member functions:

### Constructor
- **Function**: `Patent::Patent(const std::string& name, int seriesRequired)`
  - **Parameters**:
    - `name_`: The name of the patent.
    - `seriesRequired_`: The required character series to access this patent.

### Public Member Functions

1. **Level Management**
   - `void Patent::levelUp(int characterSeries)`: Increases the level of a patent based on the character's series.
   - `bool Patent::canLevelUp(int characterSeries) const`: Checks if the given character can level up to the current patent.

2. **Properties**
   - `std::string Patent::getName() const`: Returns the name of the patent.
   - `int Patent::getLevel() const`: Returns the current level of the patent.
   - `int Patent::getCurrentPower() const`: Returns the current power of the patent.
   - `int Patent::getSeriesRequired() const`: Returns the required character series to access this patent.

3. **Utility Functions**
   - `std::string intToRoman(int num)`: Converts an integer to its Roman numeral representation (skipped implementation).
   - `bool isPrime(int n)`: Checks if a number is prime (skipped implementation).
   - `std::vector<std::string> getPrimeRomanNumerals()`: Returns a vector of Roman numerals representing prime numbers (skipped implementation).

4. **Patent Names Management**
   - `void Patent::loadPatentNames(const std::string& filename)`: Loads patent names from a file.
   
5. **Random Generation and Character Interaction**
   - `void Patent::generateRandomPatent(Character* character)`: Generates a random patent for a given character.
   - `void Patent::initializeRandomPatents(Character* character, int count)`: Initializes multiple random patents for a given character.
   - `void Patent::levelUpCharacterPatents(Character* character)`: Levels up all character patents.

6. **Output Functions**
   - `void Patent::printCharacterPatents()`: Prints information about the character's patents.

### Implementation Notes
- The functions `initializePrimes`, `isPrimeSeries`, and related utility functions are currently skipped in the implementation.
  
For further details, please refer to the source code or contact your team members for more context.

---
**Note**: This documentation is generated based on the available information. If there are any missing or incorrect details, please review the actual codebase.