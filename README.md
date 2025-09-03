# al-atawla-agency.comimport { useState } from "react";
import { Button } from "@/components/ui/button";
import { User, Bell } from "lucide-react";

export default function AlAtawlaAgency() {
  const [isLogin, setIsLogin] = useState(false);
  const [notifications, setNotifications] = useState([]);
  const [orders, setOrders] = useState([
    { id: 1, gameId: "123456", amount: 60, status: "تم" },
    { id: 2, gameId: "789012", amount: 120, status: "قيد التنفيذ" },
  ]);

  const updateOrderStatus = (id, newStatus) => {
    setOrders((prev) =>
      prev.map((o) => (o.id === id ? { ...o, status: newStatus } : o))
    );
    const order = orders.find((o) => o.id === id);
    if (order) {
      setNotifications((prev) => [
        `تم تحديث الطلب رقم ${id} (${order.gameId}) إلى: ${newStatus}`,
        ...prev,
      ]);
    }
  };

  return (
    <div className="bg-black text-white min-h-screen p-4">
      {/* Header */}
      <header className="flex justify-between items-center border-b border-gray-800 pb-2 mb-4">
        <h1 className="text-2xl font-bold text-yellow-400">Al-Atawla Agency</h1>
        <div className="flex items-center gap-4">
          <span className="text-green-400 font-semibold">£ 2,017.036</span>
          <Button
            onClick={() => setIsLogin(!isLogin)}
            className="bg-yellow-400 text-black px-4 py-1 rounded-xl"
          >
            <User className="w-5 h-5 inline mr-1" />
            {isLogin ? "تسجيل خروج" : "تسجيل دخول"}
          </Button>
          <Bell className="w-6 h-6 text-white" />
        </div>
      </header>

      {/* Orders */}
      <section>
        <h2 className="text-xl mb-2">📦 الطلبات</h2>
        <ul className="space-y-2">
          {orders.map((order) => (
            <li
              key={order.id}
              className="p-3 bg-gray-900 rounded-xl flex justify-between items-center"
            >
              <span>
                طلب #{order.id} - {order.gameId} - {order.amount}💰
              </span>
              <span className="text-yellow-400">{order.status}</span>
              <Button
                onClick={() => updateOrderStatus(order.id, "مكتمل ✅")}
                className="bg-green-500 text-white px-2 py-1 rounded-lg"
              >
                تحديث
              </Button>
            </li>
          ))}
        </ul>
      </section>

      {/* Notifications */}
      <section className="mt-6">
        <h2 className="text-xl mb-2">🔔 الإشعارات</h2>
        <ul className="space-y-1">
          {notifications.map((n, i) => (
            <li key={i} className="bg-gray-800 p-2 rounded-lg">
              {n}
            </li>
          ))}
        </ul>
      </section>
    </div>
  );
}
