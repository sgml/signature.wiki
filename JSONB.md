* Get length of a column `bar` in table `foo` JSONB array:

        SELECT jsonb_array_length(bar)
        FROM foo
        where baz = 'bop'

* Find/Replace JSON Text

        update foo 
        set jsonb_column = replace(jsonb_column::text, 'CALIFA', 'Khalifa')::jsonb
        where foo_uuid = '7a0be34a-9095-4a4e-b07b-337a090342c7'