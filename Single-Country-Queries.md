# Single Country Queries

All endpoints are to be called with GET request

## 1. Cases By Country
    
    - Endpoint:
        /api/cases-by-country

    - Parameters:
        1. country
            - Name of country or general region (North America, World, etc.).
            - Must be spelled and capitalized correctly (United States, China, South America).
            - Valid country names can be found in the database.
            - Not validated against the database values.

        2. start
            - Start date for the desired window of time.
        
        3. end
            - End date for the desired window of time.

        **NOTE**:
            - Dates must be in the form YYYY-MM-DD.
            - Date form is validated by the API, and will return an error if form is incorrect.

    - Output:
        - List of tuples from database of form (Date, Cases).
        - Example:
            - [["2022-01-01",51878860],["2022-01-02",54590898]]

    - Example:
        - http://127.0.0.1:5000/api/cases-by-country?country=United%20States&start=2022-01-01&end=2022-01-31

## 2. Deaths By Country

    - Endpoint:
        /api/deaths-by-country

    - Parameters:
        1. country
            - Name of country or general region (North America, World, etc.).
            - Must be spelled and capitalized correctly (United States, China, South America).
            - Valid country names can be found in the database.
            - Not validated against the database values.

        2. start
            - Start date for the desired window of time.
        
        3. end
            - End date for the desired window of time.

        **NOTE**:
            - Dates must be in the form YYYY-MM-DD.
            - Date form is validated by the API, and will return an error if form is incorrect.

    - Output:
        - List of tuples from database of form (Date, Deaths).
        - Example:
            - [["2022-01-01",51878860],["2022-01-02",54590898]]

    - Example:
        - http://127.0.0.1:5000/api/deaths-by-country?country=United%20States&start=2022-01-01&end=2022-01-31

## 3. Testing By Country

    - Endpoint:
        /api/testing-by-country

    - Parameters:
        1. country
            - Name of country or general region (North America, World, etc.).
            - Must be spelled and capitalized correctly (United States, China, South America).
            - Valid country names can be found in the database.
            - Not validated against the database values.

        2. start
            - Start date for the desired window of time.
        
        3. end
            - End date for the desired window of time.

        4. metric
            - Testing metric of choice from database.
            - Use names of columns for testing table for this parameter.
            - Validated against column names in database.
            - Will return an error if inputted metric does not match any columns in testing table.
            - Valid Metrics (ct = cumulative total):
                - t_cumulative_total
                - t_daily_change_ct
                - t_ct_per_thousand
                - t_daily_change_ct_per_thousand
                - t_short_term_positive_rate
                - t_short_term_tests_per_case

        **NOTE**:
            - Dates must be in the form YYYY-MM-DD.
            - Date form is validated by the API, and will return an error if form is incorrect.

    - Output:
        - List of tuples from database of form (Date, Indicator (how the country measured testing metrics), Inputted Metric Value)
        - Example:
            - [["2022-01-01","tests performed","727619218"],["2022-01-02","tests performed","728965883"]]

    - Example:
        - http://127.0.0.1:5000/api/testing-by-country?country=United%20States&start=2022-01-01&end=2022-01-31&metric=t_cumulative_total

## 4. Hospitalizations By Country

    - Endpoint:
        /api/hospitalizations-by-country

    - Parameters:
        1. country
            - Name of country or general region (North America, World, etc.).
            - Must be spelled and capitalized correctly (United States, China, South America).
            - Valid country names can be found in the database.
            - Not validated against the database values.

        2. start
            - Start date for the desired window of time.
        
        3. end
            - End date for the desired window of time.

        4. indicator
            - Hospitalizations indicator of choice from database.
            - Validated against values of h_indicator column in hospitalizations table.
            - Will return an error if inputted indicator does not match any values in h_indicator column in hospitalizations table.
            - Valid Indicators:
                - Daily hospital occupancy
                - Daily ICU occupancy
                - Weekly new hospital admissions
                - Weekly new ICU admissions

        5. per_million
            - Choose to view any of above indicators as per million.
            - Only accepts true or false values (case insensitive).
            - Will return an error if input is not a boolean value.

        **NOTE**:
            - Dates must be in the form YYYY-MM-DD.
            - Date form is validated by the API, and will return an error if form is incorrect.

    - Output:
        - List of tuples from database of form (Date, Indicator, Inputted Indicator Value)
        - Example:
            - [["2022-01-01","Daily ICU occupancy","18863"],["2022-01-02","Daily ICU occupancy","19606"]]

    - Example:
        - http://127.0.0.1:5000/api/hospitalizations-by-country?country=United%20States&start=2022-01-01&end=2022-01-02&indicator=Daily%20ICU%20occupancy&per_million=false

## 5. Vaccinations By Country

    - Endpoint:
        /api/vaccinations-by-country

    - Parameters:
        1. country
            - Name of country or general region (North America, World, etc.).
            - Must be spelled and capitalized correctly (United States, China, South America).
            - Valid country names can be found in the database.
            - Not validated against the database values.

        2. start
            - Start date for the desired window of time.
        
        3. end
            - End date for the desired window of time.

        4. metric
            - Vaccination metric of choice from database.
            - Use names of columns for vaccinations table for this parameter.
            - Validated against column names in database.
            - Will return an error if inputted metric does not match any columns in vaccinations table.
            - Valid Metrics:
                - v_total_vaccinations
                - v_people_fully_vaccinated
                - v_total_boosters
                - v_daily_vaccinations
                - v_people_fully_vaccinated_per_hundred
                - v_total_boosters_per_hundred

        **NOTE**:
            - Dates must be in the form YYYY-MM-DD.
            - Date form is validated by the API, and will return an error if form is incorrect.

    - Output:
        - List of tuples from database of form (Date, Inputted Metric Value)
        - Example:
            - [["2022-01-01",521918004],["2022-01-02",522418645]]

    - Example:
        - http://127.0.0.1:5000/api/vaccinations-by-country?country=United%20States&start=2022-01-01&end=2022-01-02&metric=v_total_vaccinations