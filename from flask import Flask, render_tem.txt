from flask import Flask, render_template_string, request
from flask_socketio import SocketIO, emit, join_room, leave_room
import random

app = Flask(__name__)
socketio = SocketIO(app, cors_allowed_origins="*", async_mode=None)

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>لعبة المسابقات التفاعلية</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/socket.io/4.0.1/socket.io.js"></script>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #0f3460; color: white; text-align: center; padding: 20px; }
        .card { background: #16213e; padding: 25px; border-radius: 15px; max-width: 700px; margin: auto; box-shadow: 0 10px 30px rgba(0,0,0,0.5); }
        input, button { padding: 15px; font-size: 18px; margin: 10px; border-radius: 8px; border: none; width: 80%; box-sizing: border-box; }
        input { background: #0f3460; color: white; border: 1px solid #16213e; }
        button { background: #e94560; color: white; font-weight: bold; cursor: pointer; transition: 0.3s; }
        button:hover:not(:disabled) { background: #ff4d6d; transform: translateY(-2px); }
        button:disabled { background: #53344a; color: #888; cursor: not-allowed; }
        .options-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-top: 20px; }
        .opt-btn { background: #0f3460; padding: 20px; font-size: 18px; border: 2px solid #e94560; border-radius: 8px; color: white; }
        .buzzer { background: #e63946; width: 220px; height: 220px; border-radius: 50%; font-size: 38px; color: white; box-shadow: 0 0 30px #e63946; border: none; cursor: pointer; margin: 20px auto; display: block; }
        .buzzer:active:not(:disabled) { transform: scale(0.95); }
        ul { list-style: none; padding: 0; text-align: right; }
        li { background: #0f3460; margin: 5px 0; padding: 12px 15px; border-radius: 5px; display: flex; justify-content: space-between; font-size: 18px; }
        .status-msg { font-size: 22px; font-weight: bold; margin: 15px 0; color: #4ade80; height: 30px; }
    </style>
</head>
<body>

<div class="card" id="lobby">
    <h1>🎮 لعبة التحدي الجماعية</h1>
    <input type="text" id="player-name" placeholder="أدخل اسمك الكريم..."><br>
    <input type="text" id="room-id-input" placeholder="أدخل رمز الغرفة (أو اتركه لإنشاء غرفة)..."><br>
    <button onclick="enterGame()">دخول / إنشاء الغرفة</button>
</div>

<div class="card" id="game-area" style="display:none;">
    <h2>الغرفة: <span id="room-display"></span></h2>
    
    <div id="wait-area" class="status-msg">
        انتظار انضمام لاعبين آخرين لبدء اللعبة...
    </div>
    
    <div id="question-area" style="display:none;">
        <h2 id="question-text" style="margin-bottom: 20px;"></h2>
        <div class="options-grid" id="options-container"></div>
        
        <div>
            <button id="buzzer-btn" class="buzzer" onclick="buzz()">جـرس!</button>
        </div>
        <div id="buzzer-status" class="status-msg"></div>
        
        <div id="answer-action" style="display:none; margin-top: 20px;">
            <h3>دورك في الإجابة! اختر النتيجة:</h3>
            <button onclick="submitAnswer(true)" style="background: #2a9d8f; width: auto;">إجابة صحيحة (+1)</button>
            <button onclick="submitAnswer(false)" style="background: #e76f51; width: auto;">إجابة خاطئة (-1)</button>
        </div>
    </div>

    <hr style="border: 0; border-top: 1px solid #16213e; margin: 30px 0;">
    <h3>📊 لوحة الصدارة</h3>
    <ul id="players-list"></ul>
</div>

<script>
    const socket = io();
    let currentRoom = '';
    let myName = '';

    function enterGame() {
        myName = document.getElementById('player-name').value.trim();
        const roomId = document.getElementById('room-id-input').value.trim();
        
        if(!myName) return alert("الرجاء إدخال الاسم أولاً");
        
        if(roomId) {
            socket.emit('join_room', {name: myName, room_id: roomId});
        } else {
            socket.emit('create_room', {name: myName});
        }
    }

    socket.on('room_update', (data) => {
        currentRoom = data.room_id;
        document.getElementById('lobby').style.display = 'none';
        document.getElementById('game-area').style.display = 'block';
        document.getElementById('room-display').innerText = currentRoom;
        updateScoreboard(data.players);
        
        if(!data.game_active) {
            document.getElementById('wait-area').style.display = 'block';
            document.getElementById('question-area').style.display = 'none';
        } else {
            document.getElementById('wait-area').style.display = 'none';
        }
    });

    socket.on('player_list_update', (data) => {
        updateScoreboard(data.players);
    });

    function updateScoreboard(players) {
        const list = document.getElementById('players-list');
        list.innerHTML = '';
        players.sort((a, b) => b.score - a.score).forEach(p => {
            list.innerHTML += `<li><span>${p.name}</span> <span>${p.score} نقاط</span></li>`;
        });
    }

    socket.on('gamestate_update', (data) => {
        document.getElementById('wait-area').style.display = 'none';
        document.getElementById('question-area').style.display = 'block';
        
        document.getElementById('buzzer-btn').disabled = false;
        document.getElementById('buzzer-status').innerText = '';
        document.getElementById('answer-action').style.display = 'none';
        
        document.getElementById('question-text').innerText = data.question;
        const container = document.getElementById('options-container');
        container.innerHTML = '';
        data.options.forEach((opt) => {
            container.innerHTML += `<div class="opt-btn">${opt}</div>`;
        });
    });

    function buzz() {
        socket.emit('buzz', {room_id: currentRoom});
    }

    socket.on('buzzer_claimed', (data) => {
        document.getElementById('buzzer-btn').disabled = true;
        document.getElementById('buzzer-status').innerText = 'سبقك اللاعب: ' + data.winner_name;
        if(data.is_me) {
            document.getElementById('answer-action').style.display = 'block';
        }
    });

    function submitAnswer(isCorrect) {
        socket.emit('submit_answer', {room_id: currentRoom, is_correct: isCorrect});
    }

    socket.on('answer_result', (data) => {
        alert(data.message);
    });

    socket.on('error', (data) => alert(data.message));
</script>
</body>
</html>
"""

QUESTIONS = [
    {"q": "ما هي عاصمة المملكة العربية السعودية؟", "o": ["الرياض", "جدة", "الدمام", "مكة"], "a": "الرياض"},
    {"q": "ما هو أكبر كوكب في المجموعة الشمسية؟", "o": ["المريخ", "الأرض", "المشتري", "زحل"], "a": "المشتري"},
    {"q": "كم عدد أركان الإسلام؟", "o": ["أربعة", "خمسة", "ستة", "سبعة"], "a": "خمسة"}
]

rooms = {}

@app.route('/')
def index():
    return render_template_string(HTML_TEMPLATE)

@socketio.on('create_room')
def on_create_room(data):
    room_id = ''.join(random.choices('ABCDEFGHJKLMNPQRSTUVWXYZ23456789', k=4))
    init_room(room_id, request.sid, data['name'])
    emit_room_update(room_id)

@socketio.on('join_room')
def on_join_room(data):
    room_id = data['room_id'].upper()
    if room_id not in rooms:
        return emit('error', {'message': 'الغرفة غير موجودة'})
    if rooms[room_id]['game_active']:
        return emit('error', {'message': 'اللعبة جارية بالفعل في هذه الغرفة'})
        
    join_room(room_id)
    rooms[room_id]['players'][request.sid] = {'name': data['name'], 'score': 0}
    emit_room_update(room_id)
    
    if len(rooms[room_id]['players']) >= 2 and not rooms[room_id]['game_active']:
        start_game(room_id)

def init_room(room_id, sid, name):
    join_room(room_id)
    rooms[room_id] = {
        'players': {sid: {'name': name, 'score': 0}},
        'current_q': 0,
        'game_active': False,
        'buzzer_locked': False
    }

def emit_room_update(room_id):
    room = rooms[room_id]
    emit('room_update', {
        'room_id': room_id,
        'players': list(room['players'].values()),
        'game_active': room['game_active']
    }, to=room_id)

def start_game(room_id):
    rooms[room_id]['game_active'] = True
    send_question(room_id)

def send_question(room_id):
    room = rooms[room_id]
    if room['current_q'] < len(QUESTIONS):
        room['buzzer_locked'] = False
        q_data = QUESTIONS[room['current_q']]
        options = q_data['o'].copy()
        random.shuffle(options)
        emit('gamestate_update', {
            'question': q_data['q'],
            'options': options
        }, to=room_id)
    else:
        rooms[room_id]['game_active'] = False
        emit('error', {'message': 'انتهت الأسئلة!'})

@socketio.on('buzz')
def on_buzz(data):
    room_id = data['room_id']
    room = rooms[room_id]
    if room['game_active'] and not room['buzzer_locked']:
        room['buzzer_locked'] = True
        winner_name = room['players'][request.sid]['name']
        emit('buzzer_claimed', {'winner_name': winner_name, 'is_me': False}, to=room_id)
        emit('buzzer_claimed', {'winner_name': winner_name, 'is_me': True}, to=request.sid)

@socketio.on('submit_answer')
def on_submit_answer(data):
    room_id = data['room_id']
    is_correct = data['is_correct']
    room = rooms[room_id]
    
    q_data = QUESTIONS[room['current_q']]
    player = room['players'][request.sid]
    
    if is_correct:
        player['score'] += 1
        msg = f"إجابة صحيحة! الإجابة هي ({q_data['a']})."
    else:
        player['score'] -= 1
        msg = f"إجابة خاطئة. الإجابة الصحيحة هي ({q_data['a']})."
        
    emit('answer_result', {'message': msg}, to=room_id)
    emit('player_list_update', {'players': list(room['players'].values())}, to=room_id)
    
    room['current_q'] += 1
    socketio.sleep(2)
    send_question(room_id)

@socketio.on('disconnect')
def on_disconnect():
    for room_id, room in list(rooms.items()):
        if request.sid in room['players']:
            del room['players'][request.sid]
            emit('player_list_update', {'players': list(room['players'].values())}, to=room_id)
            if len(room['players']) == 0:
                del rooms[room_id]
            break

if __name__ == '__main__':
    socketio.run(app, port=5000, allow_unsafe_werkzeug=True)