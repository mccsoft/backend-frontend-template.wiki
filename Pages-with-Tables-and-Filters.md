#How to handle pages with filters and data tables
Examples: Patient list, Product list, etc.

**Idea**: all filters are stored in URL. URL is the source of truth for us. 
**Why**: That way we will be sure that after F5 the user will see the same results. Also if URL is sent & opened by colleague, he/she will see the same results.

###How to implement it
TODO: THIS IS NOT VALID ANYMORE AND NEEDS TO BE ADJUSTED

You could copy&paste the following example and adjust `FilterProps` and parsing to it:
When you need to change a search filter just call `updateSearch({ searchString: 'qwe' })` (or any other filter parameter you want to update search for).
All current filter values (e.g. for passing to react-query) shall be taken from `parsedQueryString` (e.g. `parsedQueryString.isOnlyActive`).
```TS
    import queryString from 'query-string';


    const location = useLocation();
    const history = useHistory();
    type FilterProps = {
      isOnlyActive: boolean;
      isOnlyDeleted: boolean;
      subtenants: number[];
      searchString: string;
    } & Pagination &
      Sorting;
    const parsedQueryString: FilterProps = useMemo(() => {
      const parsedString = queryString.parse(location.search, {
        parseBooleans: true,
        parseNumbers: true,
        arrayFormat: 'bracket',
      });
      const result: Required<FilterProps> = {
        perPage: parseIntOrDefault(parsedString.perPage as any, defaultPerPage),
        page: parseIntOrDefault(parsedString.page as any, 0),
        field: (parsedString.field as string) ?? undefined,
        direction: (parsedString.direction as SortDirection) ?? undefined,
        isOnlyActive: !(parsedString.isOnlyActive === false),
        isOnlyDeleted: parsedString.isOnlyDeleted === true,
        subtenants: subtenantsFilter,
        searchString: (parsedString.searchString as string) ?? '',
        //from: parseISO(result.from),
      };

      return result;
    }, [location.search]);

    const updateSearch = useCallback((data: Partial<FilterProps>) => {
      const oldQueryString = queryString.parse(
        history.location.search.substr(1),
        {
          parseBooleans: true,
          parseNumbers: true,
          arrayFormat: 'bracket',
        },
      ) as any;

      const search = queryString.stringify(
        {
          ...oldQueryString, 
          ...data,
          // from: result.from && formatISO(result.from, { representation: 'date' }),
          // to: result.to && formatISO(result.to, { representation: 'date' }),
        },
        {
          arrayFormat: 'bracket',
        },
      );
      history.replace({ search: search });
    }, []);
```