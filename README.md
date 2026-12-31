# PL/SQL Programming on an Order Entry and HR Database (Oracle)

**15 PL/SQL programs** written against Oracle's sample **Order Entry and Human Resources (OEHR)** schema: customers, orders, products, inventories, warehouses, employees and job history. They cover anonymous blocks, stored procedures, functions, cursors, record types, collections and triggers, each with exception handling and `DBMS_OUTPUT` results.

## Programs

| # | Task | PL/SQL features |
|---|---|---|
| 1 | Display customer name, email, country and credit limit | Explicit cursor with a `LEFT JOIN`, fetch loop |
| 2 | Find the lowest of three numbers | Nested `IF` |
| 3 | `Insert_promo`: add a promotion only if its name is new | Stored procedure, duplicate check, `RAISE_APPLICATION_ERROR` |
| 4 | `Increase_Salary`: raise pay by job (10% `AD_PRES`, 8% `AD_VP`, 15% `IT_PROG`) | Function, `IF`/`ELSIF`, `NO_DATA_FOUND` handling |
| 5 | Full order details with customer and salesperson names | Custom record type `order_obj_t`, cursor `FOR` loop, `NVL` |
| 6 | Compare two employees field by field | `%TYPE` record fields, two cursors, nested procedure `print_Employee` |
| 7 to 8 | `get_employee_count`: employees per department, then label it crowded, normal or new | Function plus status rules |
| 9 | Products, stock and warehouse name for warehouse 5 | Single explicit cursor across three joined tables |
| 10 | Formatted order line: "The order 2354 includes # of product # at $# each" | Cursor over order items and products |
| 11 | `get_highest_order_total`: largest order value | Function with `MAX` |
| 12 | `Remove_History`: delete an employee's job history | Procedure, `SQL%ROWCOUNT` check |
| 13 | Online orders under $1,000 with no promotion, newest first | Record type, filtered and sorted cursor |
| 14 | Show the order date for each new online order | `BEFORE INSERT ... FOR EACH ROW` trigger using `:NEW` |
| 15 | Customer names with their order totals | `VARRAY` of a custom record type |

## How to run

1. Use an Oracle Database with the OEHR sample tables, such as [Oracle APEX](https://apex.oracle.com) (install the sample dataset from **SQL Workshop > Utilities > Sample Datasets**) or a local Oracle installation.
2. Open `plsql_code.sql` in SQL Workshop, SQL Developer or SQL*Plus, and turn on output (`SET SERVEROUTPUT ON` in SQL*Plus or SQL Developer).
3. Run each program separately. For procedures, functions and the trigger, create the object first, then run its anonymous block or test statement.
