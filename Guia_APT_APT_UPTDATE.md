# Guia APT - APT UPDATE: qué hace cada comando, cómo y por qué

20 de diciembre de 2026

## Índice

1. [Apt_re_Allow_indices](#1-Apt_re_Allow_indices)







## 1. Apt_re_Allow_indices

Y si en algún momento quisieras volver a permitir que APT descargue los índices Contents 
(los desactivamos para esquivar el mirror), borra el archivo:

```bash
sudo rm -f /etc/apt/apt.conf.d/99no-contents
sudo apt update
```

