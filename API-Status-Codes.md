# Status Codes

## 200: Success

    Meaning: successfully requested API and response returned successfully.

## 400: Bad Request Error

    Meaning: something was incorrect in the request sent to the API.

    Errors:
        1. MissingParameterError
            - Request was missing one or more required parameters.
            - Missing parameters will be included in the error message.

        2. UnknownParameterError
            - Request included one or more parameters that are not recognized.
            - Unknown parameters will be included in the error message.

        3. IncorrectParameterFormError
            - Request included one or more parameters that are not in the right form.
            - Common cases:
                - A date parameter is not in the form YYYY-MM-DD
                - For multi-country comparison queries, request did not provide at least 2 countries
            - Error message will elaborate on the violating parameter.

## 404: Not Found Error

    Meaning: the requested endpoint was not found/does not exist.

## 420: Empty Query Output Error

    Meaning: the inputted parameters created an SQL query that returned 0 rows.

## 500: Internal Server Error

    Meaning: an error, unrelated to the request, occurred in the backend code.