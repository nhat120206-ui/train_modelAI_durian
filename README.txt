# Bước 1: Tạo và kích hoạt môi trường ảo tại D:\DoAnChuyenNganh
cd /d D:\DoAnChuyenNganh\train_modelAI_durian
python -m venv venv
venv\Scripts\activate\

# Bước 2: Cài PyTorch hỗ trợ CUDA cho card GTX 1070 8GB
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# Bước 3: Cài các thư viện còn lại từ file requirements.txt
pip install -r requirements.txt