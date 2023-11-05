Weather Analyzer Script

Certainly! Here's a more precise description of the objective of the script:

# Objective:

The "Weather Analyzer" script is designed to analyze weather data stored in a database and find consecutive days with specific weather conditions. It provides users with the ability to:

1. Define Weather Conditions: Users can specify one or more weather conditions in SQL format. These conditions might include parameters such as temperature, humidity, pressure, etc., along with comparison operators like greater than, less than, or equal to.

2. Set Date Range: Users can set a date range for the analysis by specifying a start date and an end date in the format YYYY-MM-DD. The script will consider weather data within this date range for analysis.

3. Determine Consecutive Days: Users can specify a minimum consecutive days threshold. The script will identify and report periods where the defined weather conditions persist for at least the specified number of consecutive days.

4. Analyze Weather Data: The script connects to a database, retrieves the weather data, and processes it according to the user's input conditions and date range.

5. Generate Results: The script provides a summary of the analysis, including the total count of days that meet the specified conditions and, if applicable, the details of consecutive periods that meet the conditions.

In summary, the primary objective of the "Weather Analyzer" script is to assist users in finding and understanding patterns of consecutive days with specific weather conditions within a given date range stored in a database. This can be valuable for weather-related research, analysis, and decision-making.

# User's manual

Description:
    This script allows you to analyze weather data from a database to find consecutive days with specific weather conditions.

Usage:
    python3 wc_daysWhereCondition.py [OPTIONS]

Options:
    -c, --conditions [CONDITIONS]
        Specify the weather conditions to search for in SQL format. Conditions should be separated by commas and spaces.
    
    -s, --start_date [START_DATE]
        Specify the start date for the analysis in the format YYYY-MM-DD.
    
    -e, --end_date [END_DATE]
        Specify the end date for the analysis in the format YYYY-MM-DD.
    
    -m, --min_consecutive [MIN_CONSECUTIVE]
        Specify the minimum number of consecutive days with the specified conditions to consider.

Configuration:
    The script requires a configuration file (db_config.json) that defines the database connection settings and tables. The configuration file should be structured as follows:

    {
        "dbConfigs": {
            "db1": {
                "host": "DATABASE_HOST",
                "username": "DATABASE_USERNAME",
                "password": "DATABASE_PASSWORD",
                "database": "DATABASE_NAME",
                "tabledwc": "WEATHER_CONDITIONS_TABLE_NAME"
            },
            "db2": {
                ...
            },
            "dbdev": {
                ...
            }
        }
    }

    You can create configurations for different databases using the "db1", "db2", etc., keys.

Examples:
    1. Analyze weather data using "db1" configuration:
        python weather_analyzer.py -c "Temperature > 25, Humidity > 80" -s "2023-01-01" -e "2023-12-31" -m 7

    2. Analyze weather data using "db2" configuration:
        python weather_analyzer.py -c "Pressure < 1000" -s "2023-01-01" -e "2023-12-31" -m 5

Notes:
    - Replace "DATABASE_HOST", "DATABASE_USERNAME", "DATABASE_PASSWORD", "DATABASE_NAME", and "WEATHER_CONDITIONS_TABLE_NAME" with your actual database and table details in the configuration file.
    - The script calculates consecutive periods of the specified weather conditions and provides a summary of the results.

Please ensure that the "db_config.json" configuration file is correctly set up with the necessary database details.
