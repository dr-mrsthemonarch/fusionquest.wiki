**Function**: `Patent::Patent(const std::string& name, int seriesRequired)`
- **Parameters**:
  - `name_`: The name of the patent.
  - `seriesRequired_`: The required character series to access this patent.

- **Purpose**: Initializes a new instance of the `Patent` class with the given name and series requirement. Default values for other attributes are set as follows:
  - `level_ = 1`
  - `currentPower_ = 10`
  - `maxLevel_ = 10`

- **Maths**: None directly performed by this function, but it sets initial state variables.

**Function**: `void Patent::levelUp(int characterSeries)`
- **Parameters**:
  - `characterSeries`: The series of the character attempting to level up.

- **Purpose**: Increases the patent's level based on the given character's series. This function typically involves checking if the character can level up and then incrementing the patent's level accordingly.

- **Maths**: 
  - Increment operation: `level_++`

**Function**: `bool Patent::canLevelUp(int characterSeries) const`
- **Parameters**:
  - `characterSeries`: The series of the character attempting to level up.

- **Purpose**: Determines if a given character can level up the patent. This is typically checked by comparing the character's series with the required series for the current level or any higher levels.

- **Maths**: 
  - Comparison operation: `return characterSeries >= seriesRequired_`

**Function**: `std::string Patent::getName() const`
- **Purpose**: Returns the name of the patent.

- **Maths**: None.

**Function**: `int Patent::getLevel() const`
- **Purpose**: Returns the current level of the patent.

- **Maths**: None.

**Function**: `int Patent::getCurrentPower() const`
- **Purpose**: Returns the current power of the patent, which is a numerical value representing some attribute or state of the patent.

- **Maths**: None.

**Function**: `int Patent::getSeriesRequired() const`
- **Purpose**: Returns the required character series to access this patent.

- **Maths**: None.
