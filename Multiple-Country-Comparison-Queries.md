# Multiple Country Comparison Queries

**- All endpoints are to be called with GET request**

**- All API endpoints return a json object**

## 1. Compare Cases By Country
    
    - Endpoint:
        /api/compare-cases-by-country

    - Parameters:
        1. countries
            - Names of countries or general regions (North America, World, etc.).
            - At least 2 countries must be provided.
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
        - List of tuples by country from database of form {Country Name: [[Data, Total Cases],...]}
        - Example:
            - {"Canada":[["2022-01-01",1961723],["2022-01-02",2188309]],
               "United States":[["2022-01-01",51878860],["2022-01-02",54590898]]}

    - Example:
        - http://127.0.0.1:5000/api/compare-cases-by-country?countries=United%20States&countries=Canada&start=2022-01-01&end=2022-01-31

## 2. Compare Deaths By Country
    
    - Endpoint:
        /api/compare-deaths-by-country

    - Parameters:
        1. countries
            - Names of countries or general regions (North America, World, etc.).
            - At least 2 countries must be provided.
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
        - List of tuples by country from database of form {Country Name: [[Data, Total Deaths],...]}
        - Example:
            - {"Canada":[["2022-01-01",29851],["2022-01-02",30024]],
               "United States":[["2022-01-01",812587],["2022-01-02",821733]]}

    - Example:
        - http://127.0.0.1:5000/api/compare-deaths-by-country?countries=United%20States&countries=Canada&start=2022-01-01&end=2022-01-31

## 3. Compare Testing By Country
    
    - Endpoint:
        /api/compare-testing-by-country

    - Parameters:
        1. countries
            - Names of countries or general regions (North America, World, etc.).
            - At least 2 countries must be provided.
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
        - List of tuples by country from database of form {Country Name: [[Date, Indicator (how the country measured testing metrics), 
                                                            Inputted Metric Value],...]}
        - Example:
            - {"Canada":[["2022-01-01","tests performed","52758293"],["2022-01-02","tests performed","52773950"]],
               "United States":[["2022-01-01","tests performed","727619218"],["2022-01-02","tests performed","728965883"]]}

    - Example:
        - http://127.0.0.1:5000/api/compare-testing-by-country?countries=United%20States&countries=Canada&start=2022-01-01&end=2022-01-02&metric=t_cumulative_total

## 4. Compare Hospitalizations By Country

    - Endpoint:
        /api/compare-hospitalizations-by-country

    - Parameters:
        1. countries
            - Names of countries or general regions (North America, World, etc.).
            - At least 2 countries must be provided.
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
        - List of tuples by country from database of form {Country Name: [[Date, Indicator, Inputted Indicator Value],...]}
        - Example:
            - {"Canada":[["2022-01-01","Daily hospital occupancy","4061"],["2022-01-02","Daily hospital occupancy","4531"]],
               "United States":[["2022-01-01","Daily hospital occupancy","96539"],["2022-01-02",Daily hospital occupancy","102671"]]}

    - Example:
        - http://127.0.0.1:5000/api/compare-hospitalizations-by-country?countries=United%20States&countries=Canada&start=2022-01-01&end=2022-01-02&indicator=Daily%20hospital%20occupancy&per_million=false

## 5. Compare Vaccinations By Country

    - Endpoint:
        /api/compare-vaccinations-by-country

    - Parameters:
        1. countries
            - Names of countries or general regions (North America, World, etc.).
            - At least 2 countries must be provided.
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
        - List of tuples by country from database of form {Country Name: [[Date, Inputted Indicator Value],...]}
        - Example:
            - {"Canada":[["2022-01-01",68969997],["2022-01-02",68992326]],
               "United States":[["2022-01-01",521918004],["2022-01-02",522418645]]}

    - Example:
        - http://127.0.0.1:5000/api/compare-vaccinations-by-country?countries=United%20States&countries=Canada&start=2022-01-01&end=2022-01-02&metric=v_total_vaccinations