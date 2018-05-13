import tkinter
import tkinter.messagebox

class MyGUI:
    def __init__(self):
        self.main_window = tkinter.Tk()
        self.main_window.geometry('250x50')

        self.top_frame = tkinter.Frame(self.main_window)
        self.bottom_frame = tkinter.Frame(self.main_window)

        self.prompt_label = tkinter.Label(self.top_frame, text = 'Give the value:')
        self.value_entry = tkinter.Entry(self.top_frame, width = 10)

        self.prompt_label.pack(side = 'left')
        self.value_entry.pack(side = 'left')

        self.calc_button = tkinter.Button(self.bottom_frame, text = 'calculate', command = self.calculate)

        self.calc_button.pack(side = 'left')

        self.top_frame.pack()
        self.bottom_frame.pack()

        tkinter.mainloop()

    def calculate(self):
        value = int(self.value_entry.get())
        aValue = value * 0.6
        propertyTax = (aValue / 100) * 0.75
        Msg = 'Land Value = %s \nAssessment Value = %s \nProperty Tax = %s'%(value, aValue, propertyTax)
        tkinter.messagebox.showinfo('Country', Msg)
        
my_gui = MyGUI()
