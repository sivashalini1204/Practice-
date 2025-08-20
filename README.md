import psycopg2
import streamlit as st

class Database:
    def __init__(self):
        try:
            self.conn = psycopg2.connect(
                dbname="Finance Practice",
                user="postgres",
                password="sindhu",
                host="localhost",
                port="5432"
            )
            self.cur = self.conn.cursor()
            self.create_table()
        except psycopg2.OperationalError as e:
            st.error(f"Error connecting to the database: {e}")
            self.conn = None
            self.cur = None


    def create_table(self):
        if self.conn:
            self.cur.execute("""
            CREATE TABLE IF NOT EXISTS transactions (
                transaction_id VARCHAR(255) PRIMARY KEY,
                transaction_date DATE NOT NULL,
                description TEXT,
                amount DECIMAL(10, 2) NOT NULL,
                type VARCHAR(20)
            )
            """)
            self.conn.commit()

    # Create
    def create_transaction(self, transaction_id, transaction_date, description, amount, type):
        if self.conn:
            self.cur.execute("""
            INSERT INTO transactions (transaction_id, transaction_date, description, amount, type)
            VALUES (%s, %s, %s, %s, %s)
            """, (transaction_id, transaction_date, description, amount, type))
            self.conn.commit()

    # Read
    def read_transactions(self, filter_by=None, sort_by=None):
        if self.conn:
            query = "SELECT * FROM transactions"
            if filter_by and filter_by != 'All':
                query += f" WHERE type = '{filter_by}'"
            if sort_by:
                query += f" ORDER BY {sort_by}"
            self.cur.execute(query)
            return self.cur.fetchall()
        return []


    # Update (Example - Not a core requirement but good for CRUD)
    def update_transaction(self, transaction_id, new_amount):
        if self.conn:
            self.cur.execute("""
            UPDATE transactions
            SET amount = %s
            WHERE transaction_id = %s
            """, (new_amount, transaction_id))
            self.conn.commit()

    # Delete (Example - Not a core requirement but good for CRUD)
    def delete_transaction(self, transaction_id):
        if self.conn:
            self.cur.execute("""
            DELETE FROM transactions
            WHERE transaction_id = %s
            """, (transaction_id,))
            self.conn.commit()

    # Aggregations and Business Insights
    def get_total_transactions(self):
        if self.conn:
            self.cur.execute("SELECT COUNT(*) FROM transactions")
            return self.cur.fetchone()[0]
        return 0

    def get_total_revenue(self):
        if self.conn:
            self.cur.execute("SELECT SUM(amount) FROM transactions WHERE type = 'Revenue'")
            result = self.cur.fetchone()[0]
            return result if result else 0
        return 0

    def get_total_expenses(self):
        if self.conn:
            self.cur.execute("SELECT SUM(amount) FROM transactions WHERE type = 'Expense'")
            result = self.cur.fetchone()[0]
            return result if result else 0
        return 0

    def get_net_income(self):
        if self.conn:
            total_revenue = self.get_total_revenue()
            total_expenses = self.get_total_expenses()
            return total_revenue - total_expenses
        return 0

    def close_connection(self):
        if self.conn:
            self.cur.close()
            self.conn.close()# Practice-
