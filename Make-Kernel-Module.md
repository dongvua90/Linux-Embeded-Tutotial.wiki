Các Bước tối thiểu để tạo 1 Kernel Module 

1. Tạo 1 file .c chứa mã nguồn của module. Ví dụ hello_module.c
`#include <linux/init.h>
#include <linux/module.h>

static int __init hello_init(void) {
    printk(KERN_INFO "Hello, Kernel!\n");
    return 0;
}

static void __exit hello_exit(void) {
    printk(KERN_INFO "Goodbye, Kernel!\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("A simple Linux kernel module.");
MODULE_VERSION("0.1");
` 
2. Tạo 1 Makefile để biên dịch Kernel Module 
`obj-m += hello_module.o

all:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
`
lưu ý: cấu trúc file Makefile không chấp nhập dấu space ở đầu dòng, thay vào đó hãy sử dụng dấu tab 
