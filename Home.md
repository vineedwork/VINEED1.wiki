import tkinter as tk
from tkinter import messagebox, ttk, filedialog, simpledialog
from tkinter.ttk import Combobox, Treeview
import os
from fpdf import FPDF
from num2words import num2words
import ctypes
from datetime import datetime
# Hide the console window
ctypes.windll.user32.ShowWindow(ctypes.windll.kernel32.GetConsoleWindow(), 0)
# Initialize entries, logo path, and receipt number file path
entries = []
logo_file = os.path.expanduser("~\\Desktop\\kmllogo1.png")
company_stamp = os.path.expanduser("~\\Desktop\\kmlstamp1.jpg")
receipt_number_file = os.path.expanduser("~/receipt_number.txt")
def get_next_receipt_number(start_number=None, increment=False):
    """Read and update receipt number."""
    current_year = datetime.now().year
    next_receipt_num = 1  # Default
    if os.path.exists(receipt_number_file):
        with open(receipt_number_file, 'r') as file:
            data = file.read().strip()
            if data:
                last_receipt_year, last_receipt_num = map(int, data.split("/"))
                if last_receipt_year == current_year:
                    next_receipt_num = last_receipt_num if not increment else last_receipt_num + 1
                else:
                    next_receipt_num = start_number if start_number is not None else 1
            else:
                next_receipt_num = start_number if start_number is not None else 1
    else:
        next_receipt_num = start_number if start_number is not None else 1
    return f"{next_receipt_num:04d}/{current_year}", next_receipt_num
def write_receipt_number(year, number):
    """Write receipt number to storage file."""
    try:
        with open(receipt_number_file, 'w') as file:
            file.write(f"{year}/{number:04d}")
    except Exception as e:
        print(f"Exception while writing receipt number: {e}")
def amount_to_words(amount):
    """Convert an amount to words with dirhams and fils."""
    integer_part, fractional_part = divmod(float(amount.replace(",", "")), 1)
    integer_part = int(integer_part)
    fractional_part = round(fractional_part * 100)
    words = num2words(integer_part, lang='en')
    if fractional_part > 0:
        words += f" Dirhams and {num2words(fractional_part, lang='en').capitalize()} Fils Only"
    else:
        words += " Dirhams Only"
    return words.title()
def format_amount(event):
    """Format the input amount properly."""
    amount = event.widget.get().replace(",", "")
    if amount:
        try:
            formatted_amount = f"{float(amount):,.2f}"
            event.widget.delete(0, tk.END)
            event.widget.insert(0, formatted_amount)
        except ValueError:
            messagebox.showwarning("Input Error", "Please enter a valid amount.")
def cash_cheque_changed(event):
    if cash_cheque_combobox.get() == "Cash":
        entry_bank.config(state='disabled')
        entry_bank.delete(0, tk.END)
        entry_cheque_no.config(state='disabled')
        entry_cheque_no.delete(0, tk.END)
    else:
        entry_bank.config(state='normal')
        entry_cheque_no.config(state='normal')
def add_alter_entry(event=None, idx=None):
    cheque_date = entry_cheque_date.get()
    bank = entry_bank.get() if cash_cheque_combobox.get() == "Cheque" else "Cash"
    cheque_no = entry_cheque_no.get()
    amount_aed = entry_amount_table.get()
    if not cheque_date or not amount_aed:
        messagebox.showwarning("Input Error", "Cash/Cheque Date and Amount are required.")
        return
    formatted_amount = f"{float(amount_aed.replace(',', '') if amount_aed else 0):,.2f}"
    if idx is not None:
        entries[int(idx)] = (cheque_date, bank, cheque_no, formatted_amount)
    else:
        entries.append((cheque_date, bank, cheque_no, formatted_amount))
    clear_fields()
    update_table()
    
def clear_fields():
    entry_cheque_date.delete(0, tk.END)
    entry_bank.delete(0, tk.END)
    entry_cheque_no.delete(0, tk.END)
    entry_amount_table.delete(0, tk.END)
def delete_entry(event=None):
    selected_item = treeview.selection()
    if not selected_item:
        messagebox.showwarning("Selection Error", "Please select an item to delete.")
        return
    for item in selected_item:
        treeview.delete(item)
        del entries[int(item)]
    update_table()
def update_table():
    for i in treeview.get_children():
        treeview.delete(i)
    total_amount = 0
    for idx, entry in enumerate(entries):
        total_amount += float(entry[3].replace(",", ""))
        treeview.insert("", tk.END, iid=idx, values=entry)
    lbl_total_amount.config(text=f"Total: AED {total_amount:,.2f}")
    if entry_amount.get().replace(",", "") == f"{total_amount:.2f}":
        save_button.config(state='normal')
    else:
        save_button.config(state='disabled')
def on_treeview_select(event):
    selected_item = treeview.selection()[0]
    selected_entry = treeview.item(selected_item, "values")
    entry_cheque_date.delete(0, tk.END)
    entry_bank.delete(0, tk.END)
    entry_cheque_no.delete(0, tk.END)
    entry_amount_table.delete(0, tk.END)
    entry_cheque_date.insert(0, selected_entry[0])
    entry_bank.insert(0, selected_entry[1])
    entry_cheque_no.insert(0, selected_entry[2])
    entry_amount_table.insert(0, selected_entry[3])
    if selected_entry[1] == "Cash":
        cash_cheque_combobox.set("Cash")
        entry_bank.config(state='disabled')
        entry_cheque_no.config(state='disabled')
    else:
        cash_cheque_combobox.set("Cheque")
        entry_bank.config(state='normal')
        entry_cheque_no.config(state='normal')
def add_dotted_line(pdf, label, total_width):
    """Add a bold label followed by a dotted line in PDF."""
    label_width = pdf.get_string_width(label)
    pdf.set_font("Arial", 'B', 12)  # Make the label bold
    pdf.cell(label_width + 2, 10, label, ln=False)
    pdf.set_font("Arial", '', 12)  # Reset to normal font
    dot_width = pdf.get_string_width('.')
    dots_needed = int((total_width - label_width) / dot_width)
    dotted_line = '.' * dots_needed
    pdf.cell(total_width - label_width - 2, 10, dotted_line, ln=True)
def save_receipt(event=None):
    received_from = entry_received_from.get()
    date = entry_date.get()
    building = entry_building.get()
    unit = entry_unit.get()
    area = entry_area.get()
    amount = entry_amount.get()
    being = entry_being.get()
    cash_cheque = cash_cheque_combobox.get()
    cheque_no = entry_cheque_no.get()
    drawn_on = entry_bank.get()
    receipt_number = receipt_no_var.get()
    
    try:
        start_number = int(entry_start_receipt_no.get()) if entry_start_receipt_no.get() else None
    except Exception as e:
        messagebox.showwarning("Input Error", "Please enter a valid initial receipt number.")
        return
    if not received_from or not date or not amount or not being or not cash_cheque:
        messagebox.showwarning("Input Error", "Please complete all required fields.")
        return
    try:
        amount_in_words = amount_to_words(amount)
    except ValueError:
        messagebox.showwarning("Input Error", "Please enter a valid amount.")
        return
    
    save_location = filedialog.asksaveasfilename(defaultextension=".pdf", filetypes=[("PDF files", "*.pdf")], title="Save as PDF")
    if not save_location:
        return
    receipt_no_data = receipt_no_var.get().split("/")  
    current_receipt_num = int(receipt_no_data[0])
    current_year = int(receipt_no_data[1])
    try:
        pdf = FPDF()
        pdf.add_page()
        if os.path.exists(logo_file):
            try:
                pdf.image(logo_file, x=10, y=8, w=30)
            except Exception as e:
                print(f"Failed to load logo image: {e}")
                return
        else:
            messagebox.showerror("Error", f"Logo not found at {logo_file}")
            return
        pdf.set_y(10)
        pdf.set_font("Arial", size=28)
        pdf.cell(0, 10, "K.M.L REAL ESTATE", 0, 1, 'C')
        pdf.set_font("Arial", size=10)
        pdf.cell(0, 5, "TRN: 100302477300003", 0, 1, 'C')
        pdf.cell(0, 5, "P.O.Box: 26862 Dubai - U.A.E", 0, 1, 'C')
        pdf.cell(0, 5, "Tel: 04 3467700", 0, 1, 'C')
        pdf.cell(0, 5, "Email: kmlre3@gmail.com", 0, 1, 'C')
        pdf.set_y(pdf.get_y() + 5)
        pdf.line(10, pdf.get_y(), 200, pdf.get_y())
        pdf.set_y(pdf.get_y() + 6)
        pdf.set_font("Arial", 'BU', 12)
        pdf.cell(0, 10, "RECEIPT VOUCHER", 0, 1, 'C')
        pdf.set_y(pdf.get_y() + 10)
        pdf.set_font("Arial", 'B', 12)
        pdf.cell(0, 10, f"Receipt No: {receipt_number}", ln=True, align='R')
        pdf.set_font("Arial", 'B', 12)
        amount_str = f"AED: {amount}"
        date_str = f"Date: {date}"
        amount_width = pdf.get_string_width("000,000,000.00") + 10
        left_x = 10
        pdf.set_x(left_x)
        pdf.cell(amount_width, 10, amount_str, border=1)
        right_x = 200 - pdf.get_string_width(date_str) - 10
        pdf.set_xy(right_x, pdf.get_y())
        pdf.cell(0, 10, date_str, 0, 1, 'R')
        pdf.set_y(pdf.get_y() + 5)
        add_dotted_line(pdf, f"Received From: {received_from}", 190)
        pdf.ln(4)  # Updated to less space between lines to 4 units
        add_dotted_line(pdf, f"The Sum of AED: {amount_in_words}", 190)
        pdf.ln(4)
        add_dotted_line(pdf, f"Being: {being}", 190)
        pdf.ln(10)  # More space before the data box
        pdf.set_font("Arial", 'B', 12)
        pdf.cell(47, 10, "Cash/Cheque Date", 1, 0, 'C')
        pdf.cell(47, 10, "Bank", 1, 0, 'C')
        pdf.cell(47, 10, "Cheque No", 1, 0, 'C')
        pdf.cell(47, 10, "Amount (AED)", 1, 1, 'C')
        pdf.set_font("Arial", size=12)
        rows_per_page = 10  # Limit number of rows to fit on one page
        current_index = 0
        while current_index < len(entries) and rows_per_page:
            entry = entries[current_index]
            pdf.cell(47, 8, entry[0], 1, 0, 'C')
            pdf.cell(47, 8, entry[1], 1, 0, 'C')
            pdf.cell(47, 8, entry[2], 1, 0, 'C')
            pdf.cell(47, 8, entry[3], 1, 1, 'R')
            current_index += 1
            rows_per_page -= 1
        total_amount = sum(float(entry[3].replace(",", "")) for entry in entries)
        pdf.set_font("Arial", 'B', 12)
        pdf.cell(0, 10, f"Total Amount: AED {total_amount:,.2f}", 0, 1, 'R')
        # Signatures
        pdf.set_y(250)  # Position for signatures
        pdf.set_font("Arial", 'B', 12)
        pdf.cell(50, 10, "Receiver's Sign:")
        pdf.line(10, pdf.get_y() + 7, 80, pdf.get_y() + 7)
        
        pdf.set_x(140)
        pdf.cell(50, 10, "Manager")
        pdf.line(140, pdf.get_y() + 7, 200, pdf.get_y() + 7)
        
        if os.path.exists(company_stamp):
            try:
                pdf.image(company_stamp, x=145, y=pdf.get_y() + 8, w=50)
            except Exception as e:
                print(f"Failed to load company stamp: {e}")
        pdf.output(save_location)
        messagebox.showinfo("Success", f"Receipt voucher saved as PDF at {save_location}")
        entries.clear()
        write_receipt_number(current_year, current_receipt_num)
        next_receipt_number = current_receipt_num + 1
        update_table()
        receipt_no_var.set(f"{next_receipt_number:04d}/{current_year}")
        last_receipt_var.set(f"Your last receipt number was: {current_receipt_num:04d}/{current_year}")
        clear_fields()
    except Exception as e:
        print(f"Exception occurred: {e}")
        messagebox.showerror("Error", f"Failed to save file:\n{e}")
def show_details():
    details_frame.grid(row=2, column=0, padx=10, pady=10, sticky="nsew", columnspan=3)
    display_frame.grid(row=3, column=0, columnspan=3, padx=10, pady=10, sticky="nsew")
    header.grid(row=0, column=1, columnspan=2, pady=5)
    sub_header.grid(row=1, column=1, columnspan=2, pady=5)
    back_button.grid(row=0, column=0, padx=20, pady=10, sticky="w")
    status_frame.grid(row=0, column=2, rowspan=4, padx=5, pady=5, sticky="ne")
    lbl_total_amount.grid(row=4, column=0, columnspan=3, pady=10, sticky="e")
    receipt_button.grid_forget()
    root.grid_rowconfigure(3, weight=1)
    root.grid_columnconfigure(2, weight=1)
    display_frame.grid_rowconfigure(0, weight=1)
    display_frame.grid_columnconfigure(0, weight=1)
    # Load the last receipt number when showing details
    if os.path.exists(receipt_number_file):
        with open(receipt_number_file, 'r') as file:
            last_saved_year, last_saved_number = map(int, file.read().strip().split("/"))
            last_receipt_formatted = f"{last_saved_number:04d}/{last_saved_year}"
            last_receipt_var.set(f"Your last receipt number was: {last_receipt_formatted}")
            next_receipt_number = last_saved_number + 1
            receipt_no_var.set(f"{next_receipt_number:04d}/{last_saved_year}")
def go_back():
    header.grid_forget()
    sub_header.grid_forget()
    details_frame.grid_forget()
    display_frame.grid_forget()
    status_frame.grid_forget()
    lbl_total_amount.grid_forget()
    back_button.grid_forget()
    receipt_button.grid(row=0, column=0, padx=20, pady=20)
def disable_start_receipt_no(event=None):
    entry_start_receipt_no.config(state='disabled')
def on_start_receipt_no_change(event):
    try:
        start_number = int(entry_start_receipt_no.get())
        current_year = datetime.now().year
        receipt_no_var.set(f"{start_number:04d}/{current_year}")
    except ValueError:
        receipt_no_var.set(get_next_receipt_number(increment=False)[0])
def prompt_password():
    password = simpledialog.askstring("Password", "Enter password:", show="*")
    if password == "0000":
        entry_start_receipt_no.config(state='normal')
        lbl_password_status.config(text="Password accepted. You can now edit the Initial Receipt No.", fg='green')
    else:
        lbl_password_status.config(text="Password incorrect. Cannot edit the Initial Receipt No.", fg='red')
def on_closing():
    if messagebox.askokcancel("Quit", "Do you really want to quit?"):
        root.destroy()
# Tkinter root setup
root = tk.Tk()
root.state('zoomed')
root.title("Receipt Voucher")
root.configure(bg='lightgray')
root.protocol("WM_DELETE_WINDOW", on_closing)
# Initial UI Elements
receipt_button = tk.Button(root, text="Receipt Voucher", font=('Arial', 20, 'bold'), command=show_details, bg='lightgray')
receipt_button.grid(row=0, column=0, padx=20, pady=20)
back_button = tk.Button(root, text="Back", font=('Arial', 12), command=go_back, bg='lightgray')
# Status Frame Setup (Left side of UI)
status_frame = tk.Frame(root, bg='lightgray')
lbl_password_status = tk.Label(status_frame, text="Enter password to edit Initial Receipt No:", bg='lightgray')
entry_start_receipt_no = tk.Entry(status_frame, width=30, state='disabled')
entry_start_receipt_no.bind("<KeyRelease>", on_start_receipt_no_change)
button_password = ttk.Button(status_frame, text="Enter (0000)", command=prompt_password)
last_receipt_var = tk.StringVar(value="")
if os.path.exists(receipt_number_file):
    last_saved_year, last_saved_number = map(int, open(receipt_number_file, 'r').read().strip().split("/"))
    last_receipt_formatted = f"{last_saved_number:04d}/{last_saved_year}"
else:
    last_receipt_formatted = "0000/0000"
last_receipt_var.set(f"Your last receipt number was: {last_receipt_formatted}")
label_last_receipt = tk.Label(status_frame, textvariable=last_receipt_var, bg='lightgray')
lbl_password_status.grid(row=0, column=0, padx=5, pady=2, sticky="w")
entry_start_receipt_no.grid(row=1, column=0, padx=5, pady=2, sticky="w")
button_password.grid(row=1, column=1, padx=5, pady=2, sticky="w")
label_last_receipt.grid(row=2, column=0, padx=5, pady=2, sticky="w", columnspan=2)
# Headers
header = tk.Label(root, text="K.M.L REAL ESTATE", font=('Arial', 16, 'bold'), bg='lightgray')
sub_header = tk.Label(root, text="RECEIPT VOUCHER", font=('Arial', 16, 'bold'), bg='lightgray')
# Details Frame Setup
details_frame = tk.Frame(root, bg='lightgray', bd=2, relief=tk.RIDGE)
receipt_no_var = tk.StringVar(value=get_next_receipt_number(increment=False)[0])
# Row for Receipt No
tk.Label(details_frame, text="Receipt No:", bg='lightgray').grid(row=0, column=0, padx=5, pady=5, sticky="e")
receipt_no_lbl = tk.Label(details_frame, textvariable=receipt_no_var, bg='lightgray')
receipt_no_lbl.grid(row=0, column=1, padx=5, pady=5, sticky="w")
# Row for Date and Building
tk.Label(details_frame, text="Date:", bg='lightgray').grid(row=1, column=0, padx=5, pady=5, sticky="e")
entry_date = tk.Entry(details_frame, width=35)
entry_date.grid(row=1, column=1, padx=5, pady=5)
tk.Label(details_frame, text="Building:", bg='lightgray').grid(row=1, column=2, padx=5, pady=5, sticky="e")
entry_building = tk.Entry(details_frame, width=35)
entry_building.grid(row=1, column=3, padx=5, pady=5)
# Row for Received From and Unit
tk.Label(details_frame, text="Received From:", bg='lightgray').grid(row=2, column=0, padx=5, pady=5, sticky="e")
entry_received_from = tk.Entry(details_frame, width=35)
entry_received_from.grid(row=2, column=1, padx=5, pady=5)
tk.Label(details_frame, text="Unit:", bg='lightgray').grid(row=2, column=2, padx=5, pady=5, sticky="e")
entry_unit = tk.Entry(details_frame, width=35)
entry_unit.grid(row=2, column=3, padx=5, pady=5)
# Row for Being and Area
tk.Label(details_frame, text="Being:", bg='lightgray').grid(row=3, column=0, padx=5, pady=5, sticky="e")
entry_being = tk.Entry(details_frame, width=35)
entry_being.grid(row=3, column=1, padx=5, pady=5)
tk.Label(details_frame, text="Area:", bg='lightgray').grid(row=3, column=2, padx=5, pady=5, sticky="e")
entry_area = tk.Entry(details_frame, width=35)
entry_area.grid(row=3, column=3, padx=5, pady=5)
# Horizontal Frame for amounts and cheque details
horizontal_frame = tk.Frame(details_frame, bg="lightgray")
horizontal_frame.grid(row=4, column=0, columnspan=4, pady=10, sticky="nsew")
tk.Label(horizontal_frame, text="Amount:", bg='lightgray').grid(row=0, column=0, padx=5, pady=5, sticky="e")
entry_amount = tk.Entry(horizontal_frame, width=20)
entry_amount.grid(row=0, column=1, padx=5, pady=5)
entry_amount.bind("<FocusOut>", format_amount)
tk.Label(horizontal_frame, text="Cash/Cheque:", bg='lightgray').grid(row=0, column=2, padx=5, pady=5, sticky="e")
cash_cheque_combobox = Combobox(horizontal_frame, values=["Cash", "Cheque"], width=20, state="readonly")
cash_cheque_combobox.grid(row=0, column=3, padx=5, pady=5)
cash_cheque_combobox.current(0)
cash_cheque_combobox.bind("<<ComboboxSelected>>", cash_cheque_changed)
tk.Label(horizontal_frame, text="Cash/Cheque Date:", bg='lightgray').grid(row=0, column=4, padx=5, pady=5, sticky="e")
entry_cheque_date = tk.Entry(horizontal_frame, width=20)
entry_cheque_date.grid(row=0, column=5, padx=5, pady=5)
tk.Label(horizontal_frame, text="Bank:", bg='lightgray').grid(row=0, column=6, padx=5, pady=5, sticky="e")
entry_bank = tk.Entry(horizontal_frame, width=20)
entry_bank.grid(row=0, column=7, padx=5, pady=5)
tk.Label(horizontal_frame, text="Cheque No:", bg='lightgray').grid(row=0, column=8, padx=5, pady=5, sticky="e")
entry_cheque_no = tk.Entry(horizontal_frame, width=20)
entry_cheque_no.grid(row=0, column=9, padx=5, pady=5)
tk.Label(horizontal_frame, text="Amount AED:", bg='lightgray').grid(row=0, column=10, padx=5, pady=5, sticky="e")
entry_amount_table = tk.Entry(horizontal_frame, width=20)
entry_amount_table.grid(row=0, column=11, padx=5, pady=5)
entry_amount_table.bind("<FocusOut>", format_amount)
# Action Buttons
buttons_frame = tk.Frame(details_frame, bg='lightgray')
buttons_frame.grid(row=5, column=0, columnspan=4, pady=10)
add_button = ttk.Button(buttons_frame, text="Add", command=lambda: add_alter_entry())
add_button.grid(row=0, column=0, padx=10, pady=10)
add_button.bind("<Return>", add_alter_entry)
alter_button = ttk.Button(buttons_frame, text="Alter", command=lambda: add_alter_entry(int(treeview.selection()[0]) if treeview.selection() else None))
alter_button.grid(row=0, column=1, padx=10, pady=10)
delete_button = ttk.Button(buttons_frame, text="Delete", command=delete_entry)
delete_button.grid(row=0, column=2, padx=10, pady=10)
delete_button.bind("<Return>", delete_entry)
save_button = ttk.Button(buttons_frame, text="Save", command=save_receipt)
save_button.grid(row=0, column=3, padx=10, pady=10)
save_button.bind("<Return>", save_receipt)
save_button.config(state='disabled')
# Display Frame Setup
display_frame = tk.Frame(root, bg='lightgray', bd=2, relief=tk.RIDGE)
# Create Treeview with Excel-like Style
style = ttk.Style()
style.configure("Treeview", background="white", foreground="black", rowheight=25, fieldbackground="white", bordercolor="black", borderwidth=1)
style.configure("Treeview.Heading", font=('Arial', 12, 'bold'), background='lightgrey', foreground='black', bordercolor='black', borderwidth=1)
style.map("Treeview", background=[("selected", "blue")], foreground=[("selected", "white")])
vscroll = ttk.Scrollbar(display_frame, orient="vertical", command=lambda *args: treeview.yview(*args))
vscroll.pack(side=tk.RIGHT, fill=tk.Y)
hscroll = ttk.Scrollbar(display_frame, orient="horizontal", command=lambda *args: treeview.xview(*args))
hscroll.pack(side=tk.BOTTOM, fill=tk.X)
treeview = Treeview(display_frame, columns=("Cash/Cheque Date", "Bank", "Cheque No", "Amount (AED)"), show="headings", yscrollcommand=vscroll.set, xscrollcommand=hscroll.set)
treeview.heading("Cash/Cheque Date", text="Cash/Cheque Date")
treeview.heading("Bank", text="Bank")
treeview.heading("Cheque No", text="Cheque No")
treeview.heading("Amount (AED)", text="Amount (AED)")
treeview.column("Cash/Cheque Date", anchor="center", width=150)
treeview.column("Bank", anchor="center", width=150)
treeview.column("Cheque No", anchor="center", width=150)
treeview.column("Amount (AED)", anchor="e", width=150)
treeview.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)
treeview.bind("<<TreeviewSelect>>", on_treeview_select)
treeview.config(yscrollcommand=vscroll.set)
treeview.config(xscrollcommand=hscroll.set)
style.layout("Treeview", [('Treeview.treearea', {'sticky': 'nswe'})])
treeview.configure(selectmode="browse", show="headings")
lbl_total_amount = tk.Label(root, text="Total: AED 0.00", font=('Arial', 20, 'bold'), bg='lightgray')
# Hide elements initially
status_frame.grid_forget()
details_frame.grid_forget()
display_frame.grid_forget()
lbl_total_amount.grid_forget()
back_button.grid_forget()
root.mainloop()


